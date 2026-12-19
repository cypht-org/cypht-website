---
weight: 65
id: 19
title: Sharing IMAP Folders
description: "Share IMAP folders from Cypht by managing server-side access rights, and learn what your mail server and other users need."
layout: section/documentation
format: md
toc_labels:
  introduction: Introduction
  requirements: Requirements
  migadu_shared_folders: Migadu Shared Folders
  share_a_folder: Share a Folder
  access_rights: Access Rights
  manage_access: Manage Access
  troubleshooting: Troubleshooting
nav_prev:
  label: Tags & Folders
  url: /documentation/features/tags
nav_next:
  label: Contact Book
  url: /documentation/features/contact-book
---

## Introduction {#introduction}

Cypht can manage access to IMAP folders using the Access Control List (ACL) features provided by your mail server.
Sharing changes the folder's permissions on that server; it does not send an invitation, copy messages, or create a
public link.

The ACL belongs to the mailbox, so the permissions also apply when the folder is accessed from other mail clients.
The server remains responsible for enforcing the rights.

## Requirements {#requirements}

- The IMAP server must support and advertise the `ACL` capability.
- The person you share with must be an identifier the IMAP server recognizes.

ACL support and available rights vary between mail servers. Your provider or mail-server administrator can confirm
whether sharing is enabled for your account.

### Migadu Shared Folders {#migadu_shared_folders}

Migadu requires shared folders to be in the shared namespace and recipients to be in the folder owner's domain.
The default Sora namespace prefix is `Shared/`, so a shared folder can be named `Shared/folderName`. The prefix can
be configured differently on a Sora server.

To create a shared folder in Cypht:

1. Open **Folders** under the settings menu and expand your Migadu account.
2. Select **Create Folder**, enter a name such as `Shared/folderName`, and select **Create**.
3. Share the new folder with a recipient in the same domain using the steps below.

Renaming an existing personal folder into the shared namespace is not supported. For more information, see
[Migadu's Sora documentation on managing access](https://github.com/migadu/sora/blob/main/docs/SHARED_MAILBOXES.md#6-managing-access).
These restrictions are server policies, not universal IMAP or Cypht requirements.

## Share a Folder {#share_a_folder}

1. In the folder list, find the folder under the IMAP account that owns it.
2. Open that folder's **More** (three-dot) menu and choose **Share**. This option is shown only when the server advertises ACL support.
![Share folder menu context](img/docs/share-folder-menu-context.png)

3. In the sharing dialog, choose an identifier:
   - **User**: enter the user or email identifier recognized by your IMAP server.
   - **All users (anyone)** or **Guests (anonymous)**: use only if your server administrator confirms these
     identifiers are appropriate. They can grant access much more broadly than sharing with one named user.
4. Choose the [rights to grant](#access_rights). Your server may support only some rights or reject a combination.
5. Select **Save**. If the server accepts the change, the dialog displays the folder's ACL entries and their rights.
![Share folder menu context](img/docs/shared_folders_permissions.png)

If the recipient has configured their account on the same IMAP server and has **Lookup** access, they can refresh
their folder list to look for the shared folder. If Cypht is configured to show only subscribed folders, they may
also need to subscribe to it. The server determines how shared folders are listed. **Read** access is needed to open
the folder.

### Access Rights {#access_rights}

The sharing dialog offers these IMAP ACL rights:

| Right | What it allows |
|---|---|
| **Lookup** (`l`) | See the folder in folder lists and subscribe to it. |
| **Read** (`r`) | Open the folder and read its messages. |
| **Keep Seen** (`s`) | Change messages' read/unread state and retain that state across sessions. |
| **Write** (`w`) | Change message flags other than read/unread and deleted status. |
| **Insert** (`i`) | Add messages to the folder, including by copying them into it. |
| **Post** (`p`) | Send messages to the folder's submission address, if the server provides one. |
| **Create Mailbox** (`k`) | Create subfolders under the folder. |
| **Delete Mailbox** (`x`) | Delete or rename the folder. |
| **Delete Messages** (`t`) | Mark messages as deleted or remove that mark. |
| **Expunge** (`e`) | Permanently remove messages marked as deleted. |
| **Administer** (`a`) | View and change the folder's access permissions. |
| **Create** (`c`) | A legacy right for creating folders; it may also include deleting folders. |
| **Delete** (`d`) | A legacy right covering message deletion and expunging; it may also include deleting folders. |

The legacy **Create** and **Delete** rights vary between servers. Some operations require more than one right, and
the server determines which rights and combinations it supports.

## Manage Access {#manage_access}

Open the folder's **Share** dialog to review its listed identifiers and rights. Choose **Edit** beside an entry to
change its access rights, then save the change.

The dialog lists IMAP ACL rights. The server decides which rights it supports and whether it accepts the
combination you choose. Ask your server administrator if you need help interpreting a right or a server refusal.

To revoke an entire ACL entry, choose **Remove access** beside it and confirm. The server must allow your account to
change the folder's ACL.

## Troubleshooting {#troubleshooting}

:::warning
**No Share option?** Check that the selected IMAP server advertises the `ACL` capability. A provider may support IMAP
without enabling ACL, and Cypht hides the sharing action when ACL is not advertised.
:::

:::warning
**Could not save or view permissions?** The logged-in IMAP account may not have permission to change or inspect this
folder's ACL. Confirm the account's rights, the recipient identifier format, and whether the provider permits sharing.
:::

:::warning
**Server rejects the folder or recipient?** Some servers limit which folders and users can be shared with. For example,
Migadu has returned errors stating that only mailboxes in the shared namespace can be shared and that recipients must
be in the same domain. Consult your provider for its current rules and how to create a shareable folder; the required
namespace and folder naming depend on the server.
:::

:::tip
**Recipient cannot find the folder?** Granting ACL rights does not subscribe the recipient or add the folder to their
mail-client folder list. Check the recipient's account and subscription settings, and consult the server administrator
about how shared folders are discovered.
:::

:::warning
**Review broad access carefully.** ACL entries for **All users (anyone)** and **Guests (anonymous)** are not limited
to one named recipient. Use them only when that scope is intended and permitted by your organization's policy.
:::

## Related {#related}

- [Cypht folder-sharing implementation](https://github.com/cypht-org/cypht/pull/1270)
- [IMAP ACL extension (RFC 4314)](https://www.rfc-editor.org/rfc/rfc4314)
