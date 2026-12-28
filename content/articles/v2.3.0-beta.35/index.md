### 🚀 Improvements

- **[Comments (deprecated)]** The plugin manager marks Custom variables and the legacy Comments plugin as deprecated and shows each only in applications where it is enabled. ([#12479](https://github.com/nocobase/nocobase/pull/12479))
Reference: [NocoBase 2.2 release notes](https://www.nocobase.com/blog/2.2.0/)
### 🐛 Bug Fixes

- **[undefined]**
  - Workflow plugins now include Joi 17.13.9 and the MCP server includes MCP SDK 1.32.3. ([#12596](https://github.com/nocobase/nocobase/pull/12596))

  - The MCP server plugin now bundles `@hono/node-server` 2.1.13 with security fixes for HTTP request handling. ([#12603](https://github.com/nocobase/nocobase/pull/12603))

- **[server]** The web API no longer supports installing or updating plugins. Use the CLI for both operations. ([#12489](https://github.com/nocobase/nocobase/pull/12489))
Reference: [Plugin manager API reference](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts)
- **[client-v2]**
  - Fixed an issue where connected blocks ignored numeric and boolean values in filter forms after a page reload. ([#12564](https://github.com/nocobase/nocobase/pull/12564))

  - Fixed an issue that caused table rows to be recreated on first opening a table block with full height or a specified height. ([#12599](https://github.com/nocobase/nocobase/pull/12599))

  - Fixed a missing Fields button in popup subtable headers when configuring an approval form with the global UI editor off. ([#12428](https://github.com/nocobase/nocobase/pull/12428))

- **[cli]** The CLI now uses tar 8 to unpack plugins and skills and checks that gzip downloads are complete. ([#12598](https://github.com/nocobase/nocobase/pull/12598))

- **[License settings]** Validating a license and submitting a license key through the settings API now require the License settings permission. ([#12611](https://github.com/nocobase/nocobase/pull/12611))

- **[AI employees]**
  - Restricted signed-in users' AI workflow task access to their scoped task actions, preventing generic task creation and updates with arbitrary user associations. ([#12594](https://github.com/nocobase/nocobase/pull/12594))

  - Restricted signed-in users' AI conversation access to the conversation actions scoped to their own records, preventing generic actions such as export from exposing other users' conversations. ([#12615](https://github.com/nocobase/nocobase/pull/12615))

  - Fixed report previews in AI chat box blocks. The selected report stays open when another finishes in the same block. Charts stay mounted while chat messages stream, and switching versions clears the previous HTML preview. ([#12451](https://github.com/nocobase/nocobase/pull/12451))

  - Fixed an “Invalid attachment” error when sending multiple files added one at a time in AI chat. ([#12504](https://github.com/nocobase/nocobase/pull/12504))

- **[Access control]** Fixed `firstOrCreate` and `updateOrCreate` so `filterKeys` are used only to locate existing records and cannot bypass nested association permissions. Save mode and the API now exclude relation fields and large fields from record matching. ([#12600](https://github.com/nocobase/nocobase/pull/12600))

- **[Block: Gantt]** Fixed an issue that prevented users from typing custom column widths in V2 Gantt blocks. ([#12469](https://github.com/nocobase/nocobase/pull/12469))

- **[Authentication]**
  - Password sign-in now returns a validation message when the account or email field has an invalid type. ([#12562](https://github.com/nocobase/nocobase/pull/12562))

  - Classic sign-in now falls back to a local page when the return path is invalid. ([#12560](https://github.com/nocobase/nocobase/pull/12560))

- **[Flow engine]**
  - Fixed a problem that could prevent copied popups with record pickers from opening on refresh or via a direct link. ([#12565](https://github.com/nocobase/nocobase/pull/12565))

  - Fixed an issue where saving field or layout settings in an outdated editor could bring back a deleted block with missing fields. ([#12413](https://github.com/nocobase/nocobase/pull/12413))

- **[Data source: Main]** Validate collection and field option values before saving while preserving supported API parameters and custom options. ([#12566](https://github.com/nocobase/nocobase/pull/12566))

- **[Action: Custom request]** Fixed an issue where encrypted environment variables selected in V2 custom request headers, parameters, and bodies could resolve to empty values. ([#12470](https://github.com/nocobase/nocobase/pull/12470))

- **[Action: Import records]** When the database rejects a row during an Excel import, the error now names the range of rows that failed instead of the wrong row. ([#12290](https://github.com/nocobase/nocobase/pull/12290))

- **[File manager]** Built-in storage now requires a file for uploads. Editing or copying business fields in a file collection no longer assigns file storage details from the form. ([#12453](https://github.com/nocobase/nocobase/pull/12453))
Reference: [Compatibility notes](#compatibility-notes)
- **[Action: Import records Pro]**
  - Fixed an issue that could cause asynchronous Excel imports to fail when worksheet data appeared before workbook settings in an XLSX file.

  - Asynchronous Excel imports now show the failed batch’s row range when the exact row is unknown, including failures in later batches.

- **[Multi-space]** Fixed an issue where turning off space management for a role did not fully apply to space management actions.

- **[Version control]**
  - Separated version list and settings access. Turning off Version control now blocks both, and the topbar loads only the shortcut.

  - The default shortcut for creating a version is now Ctrl+Alt+V on Windows and Linux or ⌘⌥V on macOS. Existing shortcuts other than the previous default are preserved.
Reference: [Version control](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/en/ops-management/version-control/index.md)
- **[Migration manager]** Unified access to migration lists, rules and logs under the Migration manager permission.

- **[Workflow: Approval]**
  - For workflows that save data after approval, eligible applicants can again start an approval or save a new draft in the To-do Center without permission to create records directly in the collection.
Reference: [Approval](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/en/workflow/triggers/approval.md)
  - Starting an approval or saving a new draft in the To-do Center now requires permission to create records in the target collection, including when records are saved only after approval.
Reference: [Approval](https://github.com/nocobase/nocobase/blob/v2.2.63/docs/docs/en/workflow/triggers/approval.md)
- **[Email manager]** Restricted signed-in users to updating only their own mail fields, preventing cross-user mail edits and mutations of user associations through mail updates.

