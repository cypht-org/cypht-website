---
id: 3
title: Cypht integration blueprint
description: "A blueprint for embedding Cypht in another application, covering packaging, authentication, sessions, storage, routing, rendering and testing."
layout: section/integration
format: md
nav_prev:
  label: YunoHost
  url: /integration/yunohost
nav_next:
  label: Tiki integration tutorial
  url: /integration/custom-tiki-tutorial
---

## Integration blueprint {#integration_blueprint}

Cypht can run as a standalone webmail application or be integrated into a host application. Integration is more than
displaying the interface: the host and Cypht need a clear boundary for identity, sessions, user settings, requests,
assets and permissions.

This guide covers the decisions and implementation stages for a PHP host. For a practical example, follow the
[Tiki integration tutorial](/integration/custom-tiki-tutorial). The exact extension points depend on the Cypht version
you package, so pin that version and verify its configuration before implementing an adapter.

## Plan the integration {#plan_the_integration}

Before writing code, answer these questions:

1. Will Cypht run at its own URL, in an iframe, or be dispatched by the host and rendered inside a host page?
2. Is the user authenticated independently by Cypht, or does the host own login and logout?
3. Where will per-user Cypht settings, sessions and cache entries be stored?
4. Which host route will receive Cypht's forms and asynchronous requests?
5. Which application enforces access, and does that protection apply to every request, including AJAX?

Write down the chosen user identifier, settings owner and request route. These become the integration's boundaries and
should stay consistent across page loads, background requests, logout and account switching.

## 1. Choose how Cypht runs {#choose_how_cypht_runs}

There are two common deployment models:

- **Separate application**: run Cypht at its own URL. Users access and sign in to Cypht there.
- **Embedded application**: integrate Cypht into a host page or plugin. The host must handle the requests Cypht needs
  to work.

An iframe is one way to display the separate Cypht application inside a host page:

```html
<iframe
  src="https://mail.example.test/"
  title="Webmail"
  loading="lazy"
  referrerpolicy="same-origin"
  allow="clipboard-read; clipboard-write"
></iframe>
```

Configure Cypht's web server to allow the host page to display it in an iframe.

## 2. Pin and load Cypht {#pin_and_load_cypht}

Use a supported package or a pinned source revision, and make upgrades deliberate. Prefer Cypht's configuration and
extension points to patches against its core files; record any unavoidable patch and remove it when an upstream
extension point becomes available.

For a PHP host, load Cypht and the host's adapter classes before creating the Cypht dispatcher. Keep integration code
in the host application or its own package rather than editing files under Cypht's `modules/core` or `lib` directories.
If you use Cypht's `site` module, enable it in the application configuration and use its handler/module replacement
hooks for site-specific behavior.

For server-side embedding, the host initializes Cypht, dispatches page and AJAX requests, and renders the page output.
Cypht's default output handler writes directly to the response; a host that needs to capture output for its template
needs an output adapter. See the [Tiki tutorial](/integration/custom-tiki-tutorial) for a real implementation.

## 3. Define identity, authentication and session ownership {#identity_authentication_and_sessions}

Decide which application owns login and logout. Cypht can authenticate users using its own configured authentication
backend, including when it is embedded. Alternatively, an integration can connect Cypht to the host's authentication
and session. Choose deliberately; embedding alone does not require the host to authenticate Cypht users.

If the host supplies identity, implement an adapter that maps the host's authenticated user to Cypht's per-user state.
Keep user identifiers stable, isolate each user's mail settings and cache, and clear Cypht state when the host user
changes or logs out. Never pass a user's host password into browser-visible configuration.

Cypht's current configuration supports custom authentication and session classes. In `config/app.php`, the relevant
settings are `auth_type` / `auth_class` and `session_type` / `session_class`; the `modules/site/lib.php` file provides
example custom classes. Whichever approach you choose, test concurrent requests: Cypht makes parallel AJAX requests,
and holding a host session lock for the entire request can serialize or block them.

For example, configure custom classes in Cypht's `.env` file:

```dotenv
AUTH_TYPE=custom
AUTH_CLASS=Host_Cypht_Auth
SESSION_TYPE=custom
SESSION_CLASS=Host_Cypht_Session
```

Make sure the host loads these classes before Cypht initializes its session.

An authentication adapter for a host that actually validates credentials can follow Cypht's `Hm_Auth` contract:

```php
<?php

class Host_Cypht_Auth extends Hm_Auth
{
    public function check_credentials($user, $pass)
    {
        return HostIdentity::verifyPassword($user, $pass);
    }
}
```

`HostIdentity::verifyPassword()` is a placeholder for the host's own authentication service. If the integration should
reuse an already-authenticated host session instead of showing Cypht's login form, credential validation alone is not
SSO: implement and test the session bridge as well. A custom session class has a larger contract than simply reading
the host username; use Cypht's `Hm_Session` and `Hm_PHP_Session` classes in the pinned release as the implementation
reference, including session start/end, persistence, logout and user-data behavior.

## 4. Choose where settings and cache live {#settings_and_cache}

Decide whether Cypht settings belong in Cypht's own storage or in the host's per-user preferences. If you store them in
the host, implement loading, saving, deletion and migration as one adapter, and scope records to both the host user and
the relevant Cypht installation or tenant. Preserve Cypht's expected data shape and avoid silently accepting partial
or invalid settings.

For example, a host-backed preference key should be namespaced by a stable user and integration identifier rather than
being one global `cypht_settings` value:

```text
mail-settings:{tenant-id}:{host-user-id}
```

Treat that key as a design example, not Cypht's required storage format. The adapter must translate between the host's
storage API and the user-configuration interface expected by the Cypht version in use. Do not store connection
passwords in ordinary preferences; use the host's secret storage or Cypht's supported credential handling.

Treat cached data as user-sensitive. Use separate cache namespaces per user and tenant, set appropriate lifetimes, and
ensure logout or account changes cannot expose another user's cached mail data. Cypht supports a custom cache class
through its `cache_class` configuration; check the pinned version's expected interface before implementing it.

## 5. Route every request and asset correctly {#route_requests_and_assets}

The host must handle the initial page request and every Cypht form and AJAX request. Check the URL generated by each
request, including requests made after navigation, and preserve the host route and query parameters that identify the
embedded page.

For example, a host may reserve a page route and a distinct endpoint for Cypht background requests:

```text
/webmail                 host page that renders Cypht
/webmail/cypht-request   host endpoint that dispatches Cypht requests
```

These are example routes, not built-in Cypht paths. Configure Cypht's forms and JavaScript to use routes your host
actually handles. The background endpoint must use the same authentication approach and Cypht configuration as the
page route.

Cypht supports a configurable page query parameter through `page_param_name` (`PAGE_PARAM_NAME` in the environment),
added by [Cypht PR #1919](https://github.com/cypht-org/cypht/pull/1919). Choose a name that does not collide with the
host's routing parameters. Validate that behavior against the exact Cypht version you ship.

Also account for static assets, CSS and JavaScript dependencies. Avoid loading incompatible duplicate libraries or
allowing Cypht styles to unintentionally override host styles. [Cypht PR #1301](https://github.com/cypht-org/cypht/pull/1301)
added support for excluding selected JavaScript libraries from Cypht's bundle; use it where the host already supplies
those libraries and the versions are compatible.

## 6. Render within the host's permission boundary {#render_and_permissions}

For server-side embedding, apply the chosen access policy before dispatching Cypht: either let Cypht authenticate the
user, or have the host verify its user and permissions. Render the returned content inside the host's template, and
adapt response headers and document wrappers only as needed. For a plugin or widget, keep plugin-specific state
separate from a user's regular webmail state.

Ensure every page and AJAX request is protected by the selected authentication and authorization policy, not just by
hiding navigation links. Preserve CSRF protections, safe output handling and Cypht's request validation. Do not expose
Cypht endpoints or configuration outside the intended access controls.

## Tiki as an example {#tiki_as_an_example}

Tiki is a useful real-world example of a host-owned integration, including both a full webmail page and a wiki plugin
use case. Page-specific settings and routing are kept distinct from normal webmail.

In Tiki's webmail entry point, Tiki checks its feature and permissions, initializes the integration classes and site
configuration, creates `Hm_Dispatch`, and passes the resulting output into its template. Its AJAX controller dispatches
requests separately, and the wiki plugin establishes page-specific settings and session prefixes. This is a useful
implementation reference for a host with similar requirements. Browse Tiki's
[Cypht integration code](https://gitlab.com/tikiwiki/tiki/-/tree/master/lib/cypht) for its adapters; they depend on
Tiki APIs and should not be copied as generic Cypht code.

When adapting the pattern, implement the same responsibilities with your host's APIs: identity, session ownership,
settings persistence, cache isolation, permissions, request routing and rendering. Keep page- or widget-specific state
separate from the user's regular webmail state when both can be used in the same host session.

## 7. Test upgrades and failure cases {#test_the_integration}

Before shipping, test at least the following:

- A logged-in user can open Cypht, make AJAX requests and navigate without losing the host page context.
- Two different host users cannot see each other's accounts, preferences, sessions or cached data.
- Logout, user switching, expired sessions and permission removal prevent further access.
- Cypht's forms and asynchronous requests retain CSRF and request-key protections.
- Assets load correctly under the host's URL prefix and do not break host styles or JavaScript.
- Settings can be saved, reloaded, migrated and recovered from invalid or missing stored data.
- The integration still works after a Cypht upgrade, with no undocumented core patches.

Develop these tests before enabling the integration for all users. Include an AJAX request in the first working
prototype; a page that renders successfully but cannot complete background requests is not an integrated Cypht
instance.

## Upstream context {#upstream_context}

[Issue #1909](https://github.com/cypht-org/cypht/issues/1909) tracks making Cypht easier to integrate. A
[Dolibarr integration](https://github.com/cypht-org/dolibarr-cyphtWebmail) is another example of a host application
exploring this integration pattern.
