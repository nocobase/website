### 🐛 Bug Fixes

- **[client-v2]**
  - Press Ctrl+K on Windows and Linux or ⌘K on macOS to search settings. Ctrl+F and ⌘F are available again for finding text on the page. ([#12420](https://github.com/nocobase/nocobase/pull/12420))
Reference: [Version control](https://github.com/nocobase/nocobase/blob/7602d14235295cc0d908c400bdbd0a8cf6e4c7c5/docs/docs/en/ops-management/version-control/index.md)
  - Fixed a missing Fields button in popup subtable headers when configuring an approval form with the global UI editor off. ([#12428](https://github.com/nocobase/nocobase/pull/12428))

- **[Action: Import records]** When the database rejects a row during an Excel import, the error now names the range of rows that failed instead of the wrong row. ([#12290](https://github.com/nocobase/nocobase/pull/12290))

- **[Flow engine]** Fixed an issue where saving field or layout settings in an outdated editor could bring back a deleted block with missing fields. ([#12413](https://github.com/nocobase/nocobase/pull/12413))

- **[Action: Import records Pro]**
  - Asynchronous Excel imports now show the failed batch’s row range when the exact row is unknown, including failures in later batches.

  - Fixed an issue that could cause asynchronous Excel imports to fail when worksheet data appeared before workbook settings in an XLSX file.

- **[Version control]** The default shortcut for creating a version is now Ctrl+Alt+V on Windows and Linux or ⌘⌥V on macOS. Existing shortcuts other than the previous default are preserved.
Reference: [Version control](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/en/ops-management/version-control/index.md)
