### 🚀 Improvements

- **[Action: Import records]** When Excel header validation fails, the error identifies the template row and its missing column names and prompts users to download the template again. ([#11851](https://github.com/nocobase/nocobase/pull/11851))

- **[Action: Import records Pro]** When Excel header validation fails, synchronous and background Pro imports show the template row number and missing column names and prompt users to download the template again.

### 🐛 Bug Fixes

- **[client]**
  - Fixed read-only single-line and multiline text fields displaying a different value from the edit form when saved text was enclosed in double braces. ([#11794](https://github.com/nocobase/nocobase/pull/11794))

  - Completed Simplified Chinese translations for authentication pages, popup subtable forms, import and database errors, and several plugin settings. ([#11920](https://github.com/nocobase/nocobase/pull/11920))

  - Fixed an issue where a business page could cover the settings page after a menu linkage rule hid a menu item. ([#11878](https://github.com/nocobase/nocobase/pull/11878))

- **[Access control]** Removing users from a role now refreshes their role list and default role immediately. ([#11921](https://github.com/nocobase/nocobase/pull/11921))

- **[Workflow: JavaScript]** Workflow script arguments now show the full field path when several arguments reference nested fields of the same loop item. ([#11850](https://github.com/nocobase/nocobase/pull/11850))

