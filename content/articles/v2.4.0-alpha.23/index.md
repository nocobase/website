### 🎉 New Features

- **[Notification: In-app message]** Mobile layouts can now include a Message tab with an unread badge, channel filters, and links to message details. ([#11838](https://github.com/nocobase/nocobase/pull/11838))
Reference: [Mobile messages](https://github.com/nocobase/nocobase/blob/feat/mobile-layout-inbox/packages/plugins/%40nocobase/plugin-ui-layout/README.md#mobile-messages)
- **[Auth: OIDC]** Administrators can enable account selection at sign-in for individual OIDC authenticators.

### 🚀 Improvements

- **[Action: Import records]** When Excel header validation fails, the error identifies the template row and its missing column names and prompts users to download the template again. ([#11851](https://github.com/nocobase/nocobase/pull/11851))

- **[Action: Import records Pro]** When Excel header validation fails, synchronous and background Pro imports show the template row number and missing column names and prompt users to download the template again.

### 🐛 Bug Fixes

- **[client]**
  - Fixed an issue where a business page could cover the settings page after a menu linkage rule hid a menu item. ([#11878](https://github.com/nocobase/nocobase/pull/11878))

  - Fixed read-only single-line and multiline text fields displaying a different value from the edit form when saved text was enclosed in double braces. ([#11794](https://github.com/nocobase/nocobase/pull/11794))

  - Completed Simplified Chinese translations for authentication pages, popup subtable forms, import and database errors, and several plugin settings. ([#11920](https://github.com/nocobase/nocobase/pull/11920))

- **[client-v2]**
  - Fixed the field linkage rules panel being covered by the approval initiator's form in the standalone settings center. ([#11919](https://github.com/nocobase/nocobase/pull/11919))

  - Details blocks now keep the same space between visible action buttons and fields when the UI editor is closed. ([#11846](https://github.com/nocobase/nocobase/pull/11846))

- **[Workflow: JavaScript]** Workflow script arguments now show the full field path when several arguments reference nested fields of the same loop item. ([#11850](https://github.com/nocobase/nocobase/pull/11850))

- **[Access control]** Removing users from a role now refreshes their role list and default role immediately. ([#11921](https://github.com/nocobase/nocobase/pull/11921))

