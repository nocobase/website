### 🚀 Improvements

- **[client]** In the classic client, **Add menu item** now offers a single **Page** option that creates a v2 page. ([#12351](https://github.com/nocobase/nocobase/pull/12351))

### 🐛 Bug Fixes

- **[client-v2]** Fixed a missing Fields button in popup subtable headers when configuring an approval form with the global UI editor off. ([#12428](https://github.com/nocobase/nocobase/pull/12428))

- **[Flow engine]** Fixed an issue where saving field or layout settings in an outdated editor could bring back a deleted block with missing fields. ([#12413](https://github.com/nocobase/nocobase/pull/12413))

- **[Action: Import records]** When the database rejects a row during an Excel import, the error now names the range of rows that failed instead of the wrong row. ([#12290](https://github.com/nocobase/nocobase/pull/12290))

- **[AI employees]** Fixed report previews in AI chat box blocks. The selected report stays open when another finishes in the same block. Charts stay mounted while chat messages stream, and switching versions clears the previous HTML preview. ([#12451](https://github.com/nocobase/nocobase/pull/12451))

- **[Version control]** The default shortcut for creating a version is now Ctrl+Alt+V on Windows and Linux or ⌘⌥V on macOS. Existing shortcuts other than the previous default are preserved.
Reference: [Version control](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/en/ops-management/version-control/index.md)
- **[Action: Import records Pro]**
  - Asynchronous Excel imports now show the failed batch’s row range when the exact row is unknown, including failures in later batches.

  - Fixed an issue that could cause asynchronous Excel imports to fail when worksheet data appeared before workbook settings in an XLSX file.

- **[Workflow: Approval]** Starting an approval or saving a new draft in the To-do Center now requires permission to create records in the target collection, including when records are saved only after approval.
Reference: [Approval](https://github.com/nocobase/nocobase/blob/v2.2.63/docs/docs/en/workflow/triggers/approval.md)
