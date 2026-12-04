---
id: 4
title: "Integration tutorial: Tiki"
description: "Build a server-side Cypht integration using Tiki's webmail implementation as a reference."
layout: section/integration
format: md
nav_prev:
  label: Integration blueprint
  url: /integration/custom
---

## What you will build {#overview}

This tutorial walks through the pieces needed to reconstruct the integration pattern behind Tiki's webmail page:
Tiki authenticates the user, dispatches Cypht inside a Tiki request, and renders Cypht's output in a Tiki template.
Cypht's AJAX requests go through a separate Tiki service. The optional final section explains the additional
considerations for embedding Cypht in a wiki page.

The examples below show individual contracts and configuration; they are not a complete replacement for Tiki's integration code.

This tutorial uses [Tiki 30](https://doc.tiki.org/Tiki30) and [Cypht 2.15.0](https://github.com/cypht-org/cypht/releases/tag/v2.15.0) as reference versions. APIs and settings may differ in other versions. See the
[integration blueprint](/integration/custom) for the broader design choices.

## 1. Prepare Cypht and its assets {#prepare}

Start with an installed Tiki development site, a test user and a test mailbox. This walkthrough assumes Cypht has not
yet been added as a dependency.

From the Tiki root, add the reference Cypht version to Tiki's bundled Composer project:

```bash
composer --working-dir=vendor_bundled require 'jason-munro/cypht:2.15.0' --no-scripts
```

This updates `vendor_bundled/composer.json` and its lock file. The `--no-scripts` option prevents Composer setup hooks
from running before the integration and its Cypht preparation are in place; it also skips Tiki's other Composer hooks.
After implementing the integration, run the applicable Tiki setup steps for your checkout. Do not treat this command
alone as a complete Tiki installation.

Configure Cypht and generate its module configuration, JavaScript and CSS using the setup process for the pinned
version. Make the generated assets available to the web server and give Cypht's storage directories the permissions
required by the web server user. Keep host adapters outside Cypht's vendor directory so they are not lost on a
dependency update.

Tiki's [`PatchCypht` setup class](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/core/Tiki/Composer/PatchCypht.php)
is a reference for its package preparation, including the Tiki module, generated configuration and assets. Use your
host's own deployment paths and error handling rather than assuming Tiki's paths apply elsewhere.

## 2. Create the integration bootstrap {#bootstrap}

Create `lib/cypht/integration/bootstrap.php` in Tiki. Include it **after Tiki has initialized**, so Tiki's Composer
autoloader and session are already available. This file is not an endpoint; configure the web server to deny direct
access to it.

The following example uses the Composer location from step 1 and the asset location used by Tiki's integration:

```php
<?php

$tikiRoot = dirname(__DIR__, 3);

define('VENDOR_PATH', $tikiRoot . '/vendor_bundled/vendor/');
define('APP_PATH', VENDOR_PATH . 'jason-munro/cypht/');
define('CONFIG_PATH', APP_PATH . 'config/');
define('WEB_ROOT', 'vendor_bundled/vendor/jason-munro/cypht/');
define('ASSETS_PATH', 'public/generated/assets/');
define('DEBUG_MODE', false);
define('CACHE_ID', 'tutorial-assets-v1');

require_once APP_PATH . 'lib/framework.php';

// Create these adapters in steps 3, 4 and 5.
require_once __DIR__ . '/Tutorial_Cypht_Output.php';
require_once __DIR__ . '/Tiki_Hm_Custom_Auth.php';
require_once __DIR__ . '/Tiki_Hm_Custom_Session.php';
require_once __DIR__ . '/Tiki_Hm_User_Config.php';
require_once __DIR__ . '/Tiki_Hm_Site_Config_File.php';

if (! is_file(APP_PATH . '.env')) {
    throw new RuntimeException('Cypht .env file is missing');
}

$environment = Hm_Environment::getInstance();
$environment->load();

$siteId = getenv('CYPHT_SITE_ID');
if ($siteId === false || $siteId === '') {
    throw new RuntimeException('CYPHT_SITE_ID is missing from the Cypht environment');
}
define('SITE_ID', $siteId);
```

Add a unique, stable `CYPHT_SITE_ID` to the Cypht `.env` file prepared in step 1. For example, generate a value with
`php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'` and add it as `CYPHT_SITE_ID=the-generated-value`. Use the same
value for every request and server instance of this installation. Keep the `.env` file outside version control and
restore it when deploying or updating the vendor package.

Adjust the paths to match your deployment, including the asset URLs when Tiki is installed under a subdirectory.
Change `CACHE_ID` when publishing new assets so browsers can pick them up. The adapter files are not supplied by
Cypht: create them in the following steps before using this bootstrap. This example uses the user-settings adapter
to store settings in Tiki preferences, as described in step 4.

In both the webmail entry point and the AJAX service, load the bootstrap after Tiki's authentication and permission
checks. Initialize the user session as described in step 4, then create the site object from step 5 and define the
default constants before dispatching:

```php
<?php

// After loading the bootstrap and initializing the user session.
$config = new Tiki_Hm_Site_Config_File();
$environment->define_default_constants($config);
```

Neither the bootstrap nor this snippet authenticates the user or replaces Tiki's session. Steps 6 and 7 describe the
separate page and AJAX request flows. Compare the pinned Cypht `index.php` and Tiki's
[`classes.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/classes.php) when adapting this
example to another version.

## 3. Implement an output adapter {#output_adapter}

Cypht's default `Hm_Output_HTTP` writes the response directly. To place Cypht inside a Tiki template, implement an
output class whose `send_response($response, $input)` returns the response body and handles the headers in
`$input['http_headers']`. Load it from the bootstrap and set its class name as `output_class` in the site configuration.

For example, a small Tiki-oriented adapter can forward headers using Cypht's HTTP helper and return the body:

```php
<?php

class Tutorial_Cypht_Output
{
    public function send_response($response, $input = [])
    {
        $headers = $input['http_headers'] ?? [];
        foreach ($headers as $name => $value) {
            Hm_Functions::header("$name: $value");
        }

        return $response;
    }
}
```

Make sure headers are sent before the host emits its template. A different host may need to collect headers in a
response object instead. Tiki's
[`Tiki_Hm_Output_HTTP.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/Tiki_Hm_Output_HTTP.php)
is its production adapter.

## 4. Bridge identity, sessions and user settings {#session_and_settings}

For the Tiki webmail pattern, use the signed-in Tiki user as the Cypht user. This choice is specific to this example:
other integrations can keep Cypht's own login instead.

### Authentication {#authentication}

Create `lib/cypht/integration/Tiki_Hm_Custom_Auth.php`. Cypht can call this adapter when it needs to verify
credentials; Tiki remains responsible for signing in the user and enforcing access to each route.

```php
<?php

class Tiki_Hm_Custom_Auth extends Hm_Auth
{
    public function check_credentials($user, $pass)
    {
        $result = TikiLib::lib('user')->validate_user($user, $pass);
        return is_array($result) && ! empty($result[0]);
    }
}
```

This follows Tiki's two-argument call to `validate_user`, including its default login-validation behavior. The result
can also be `false`, so the example checks for an array before reading its first element. It does not create a Tiki
session or replace Tiki's login flow, including any multi-factor or external authentication. Tiki's
[`Tiki_Hm_Custom_Auth.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/Tiki_Hm_Custom_Auth.php)
is its integration's reference implementation.

### Session state {#session_bridge}

After Tiki has authenticated and authorized the request, load the bootstrap and bind Cypht's session namespace to
that verified user. Run this initialization for both the page and AJAX requests, before dispatching:

```php
<?php

require_once $tikipath . '/lib/cypht/integration/bootstrap.php';

if (($_SESSION['cypht']['username'] ?? null) !== $user) {
    unset($_SESSION['cypht']);
}

$_SESSION['cypht']['username'] = $user;
$_SESSION['cypht']['preference_name'] = 'cypht_user_config';
$_SESSION['cypht']['request_key'] ??= Hm_Crypt::unique_id();
```

Here `$user` must come from Tiki's authenticated session, never from request parameters. The page and service must
perform their own feature and permission checks before this code. Clearing the namespace when the user changes prevents
the new user from inheriting the previous user's Cypht state.

Create `lib/cypht/integration/Tiki_Hm_Custom_Session.php` to connect Cypht's session interface to this namespace.
For example, its `get` and `set` methods can distinguish ordinary session values from user settings:

```php
<?php

abstract class Tiki_Hm_Custom_Session extends Hm_Session
{
    public function get($name, $default = false, $user = false)
    {
        $data = $user
            ? ($_SESSION['cypht']['user_data'] ?? [])
            : ($_SESSION['cypht'] ?? []);

        return array_key_exists($name, $data) ? $data[$name] : $default;
    }

    public function set($name, $value, $user = false)
    {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            throw new RuntimeException('Tiki session must be open for Cypht writes');
        }

        if ($user) {
            $_SESSION['cypht']['user_data'][$name] = $value;
        } else {
            $_SESSION['cypht'][$name] = $value;
        }
    }
}
```

This is an **incomplete, abstract example**, not a usable session adapter. Complete the remaining `Hm_Session`
methods, including session checks, authentication, deletion, cleanup and logout, then make the class concrete.
The session check must rely on the verified Tiki user, not merely on the existence of a PHP session. Do not destroy
Tiki's entire session when clearing Cypht state.

The example assumes the PHP session remains open while Cypht writes. If you close it early for parallel AJAX requests,
implement safe reopening and locking for **all** writes and deletions. See Tiki's
[`Tiki_Hm_Custom_Session.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/Tiki_Hm_Custom_Session.php)
for the wider contract and its concurrency handling.

### User settings {#user_settings}

To keep personal settings in Tiki, create `lib/cypht/integration/Tiki_Hm_User_Config.php` as an `Hm_Config` adapter.
The following illustrates the Tiki preference operations with one non-sensitive setting; it is not the complete
adapter or Cypht's full settings format:

```php
<?php

$tiki = TikiLib::lib('tiki');
$stored = $tiki->get_user_preference($user, 'cypht_user_config');
$settings = $stored === null ? [] : json_decode($stored, true, 512, JSON_THROW_ON_ERROR);

if (! is_array($settings)) {
    throw new RuntimeException('Invalid Cypht user settings');
}

$settings['theme_setting'] = 'default';
$encoded = json_encode($settings, JSON_THROW_ON_ERROR);
if ($tiki->set_user_preference($user, 'cypht_user_config', $encoded) === false) {
    throw new RuntimeException('Could not save Cypht user settings');
}
```

Use the authenticated username for both reads and writes. The actual adapter must implement Cypht's load, reload and
save behavior, initialize defaults, and coordinate session data and concurrent updates; see
[`Tiki_Hm_User_Config.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/Tiki_Hm_User_Config.php).

## 5. Configure the adapters and routes {#configuration}

Create `lib/cypht/integration/Tiki_Hm_Site_Config_File.php`. Like Tiki's site-config adapter, it extends Cypht's
`Hm_Site_Config_File` and applies host-specific settings after loading Cypht's generated configuration. The following
is a starting point for the personal-webmail example:

```php
<?php

class Tiki_Hm_Site_Config_File extends Hm_Site_Config_File
{
    public $settings_per_page = false;

    public function __construct()
    {
        global $user;

        parent::__construct();
        $this->set('auth_type', 'custom');
        $this->set('auth_class', 'Tiki_Hm_Custom_Auth');
        $this->set('session_type', 'custom');
        $this->set('session_class', 'Tiki_Hm_Custom_Session');
        $this->set('session_prefix', 'cypht');
        $this->set('output_class', 'Tutorial_Cypht_Output');
        $this->set('user_config_type', 'custom:Tiki_Hm_User_Config');
        $this->set('extra_ajax_request_data', 'hm_session_prefix:cypht');

        $previousContext = TikiLib::setExternalContext(true);
        try {
            $endpoint = TikiLib::lib('service')->getUrl([
                'controller' => 'cypht',
                'action' => 'ajax',
            ]);
        } finally {
            TikiLib::setExternalContext($previousContext);
        }
        $this->set('custom_ajax_request_endpoint', $endpoint);

        if (! isset($_SESSION['cypht']['user_data'])) {
            $userConfig = new Tiki_Hm_User_Config($this);
            $userConfig->load($user);
            $_SESSION['cypht']['user_data'] = $userConfig->dump();
        }
    }
}
```

The class names must match the adapters created in steps 3 and 4. The example uses the fixed `cypht` session
namespace and loads the user's saved settings when that namespace has no user data. The AJAX URL points to the service
you will create in step 7; Tiki's external URL context supplies the absolute URL Cypht's JavaScript expects. Ensure
Tiki's public base URL is correctly configured for your deployment.

After the checks and session initialization in step 4, both the page and AJAX service construct
`new Tiki_Hm_Site_Config_File()` and call `define_default_constants($config)` before dispatching, as shown in step 2.
This starting point is not a replacement for Tiki's full
[`Tiki_Hm_Site_Config_File.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/cypht/integration/Tiki_Hm_Site_Config_File.php):
the reference also configures caching and Sieve, adjusts output and handler modules, and registers assets. Rebuild
the behavior your integration needs, including the page rendering and asset handling in step 6.

## 6. Build the webmail entry point {#page_request}

Create a Tiki entry point and template that perform the following steps in order:

1. Load Tiki, check the webmail feature and the user's permissions, and require a signed-in user.
2. Initialize the namespaced Cypht session for that user and load the integration bootstrap.
3. Construct the configured site object and create `Hm_Dispatch` with it.
4. Take `$dispatcher->output` from the custom output adapter and insert it into the host template. Include Cypht's
   generated CSS and JavaScript through Tiki's asset system, and adapt document wrappers so the host does not nest
   an entire HTML document inside its page.
5. Preserve Cypht's request-key handling in the rendered page; do not disable its request validation to make AJAX work.
   The page route must handle Cypht form submissions as well as initial page loads.

Tiki's [`tiki-webmail.php`](https://gitlab.com/tikiwiki/tiki/-/blob/master/tiki-webmail.php) and
[`tiki-webmail.tpl`](https://gitlab.com/tikiwiki/tiki/-/blob/master/templates/tiki-webmail.tpl) show the complete
entry point and template. The entry point accepts either `tiki_p_use_webmail` or `tiki_p_use_group_webmail`, after
checking the feature and signed-in user.

## 7. Build the AJAX service {#ajax}

Create a host service at the configured AJAX endpoint:

1. Apply the same authentication and authorization policy as the page request, and validate any host-specific
   session-prefix input before using it.
2. Initialize the same Cypht environment and adapter configuration, using the matching session namespace.
3. Dispatch the request and return the Cypht response body and headers without wrapping them in the host's HTML
   template. Preserve Cypht's request-key and input validation.
4. Test parallel requests and settings updates. If the host closes its PHP session to permit concurrency, the session
   adapter must safely reopen and close it for writes.

Compare your implementation with
[`Services_Cypht_Controller`](https://gitlab.com/tikiwiki/tiki/-/blob/master/lib/core/Services/Cypht/Controller.php).
Its session handling depends on Tiki's own adapter; do not copy the early session close without the corresponding
write-handling behavior.

## 8. Test the result {#verify}

Enable the webmail feature and grant the test user's group the necessary permissions on the development site. Then:

1. Open the host webmail page and configure the test mailbox.
2. Open a folder and read a test message. In the browser's network panel, confirm AJAX requests reach the host service
   and receive Cypht responses rather than an HTML login or host page.
3. Save a setting, reload the page and confirm the setting persists.
4. Test with two users; neither should see the other's personal settings or cached mail.
5. Sign out, switch users and remove permission. Verify the page **and** AJAX service enforce the intended access rules.
