### 🐛 Bug Fixes

- **[client-v2]**
  - Fixed an issue that caused table rows to be recreated on first opening a table block with full height or a specified height. ([#12599](https://github.com/nocobase/nocobase/pull/12599))

  - Fixed an issue where connected blocks ignored numeric and boolean values in filter forms after a page reload. ([#12564](https://github.com/nocobase/nocobase/pull/12564))

- **[cli]** The CLI now uses tar 8 to unpack plugins and skills and checks that gzip downloads are complete. ([#12598](https://github.com/nocobase/nocobase/pull/12598))

- **[undefined]**
  - Workflow plugins now include Joi 17.13.9 and the MCP server includes MCP SDK 1.32.3. ([#12596](https://github.com/nocobase/nocobase/pull/12596))

  - The MCP server plugin now bundles `@hono/node-server` 2.1.13 with security fixes for HTTP request handling. ([#12603](https://github.com/nocobase/nocobase/pull/12603))

- **[AI employees]** Restricted signed-in users' AI workflow task access to their scoped task actions, preventing generic task creation and updates with arbitrary user associations. ([#12594](https://github.com/nocobase/nocobase/pull/12594))

- **[Flow engine]** Fixed a problem that could prevent copied popups with record pickers from opening on refresh or via a direct link. ([#12565](https://github.com/nocobase/nocobase/pull/12565))

- **[Data source: Main]** Validate collection and field option values before saving while preserving supported API parameters and custom options. ([#12566](https://github.com/nocobase/nocobase/pull/12566))

- **[Access control]** Fixed `firstOrCreate` and `updateOrCreate` so `filterKeys` are used only to locate existing records and cannot bypass nested association permissions. Save mode and the API now exclude relation fields and large fields from record matching. ([#12600](https://github.com/nocobase/nocobase/pull/12600))

- **[Email manager]** Restricted signed-in users to updating only their own mail fields, preventing cross-user mail edits and mutations of user associations through mail updates.

