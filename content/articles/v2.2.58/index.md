### 🎉 New Features

- **[client-v2]** Mobile pages now support a Settings block where users can switch between available roles and sign out. ([#11952](https://github.com/nocobase/nocobase/pull/11952))
Reference: [Mobile layout](https://docs.nocobase.com/en/interface-builder/ui-layout/mobile)
### 🚀 Improvements

- **[Collection: Connect to foreign data (FDW) (deprecated)]** The FDW collection plugin is deprecated and appears in the plugin manager only where it is already enabled. ([#11974](https://github.com/nocobase/nocobase/pull/11974))
Reference: [FDW](https://docs.nocobase.com/handbook/collection-fdw)
### 🐛 Bug Fixes

- **[Workflow]** The modern mobile tab bar now supports workflow todos, with a pending count and separate views for pending and completed approvals. ([#11927](https://github.com/nocobase/nocobase/pull/11927))

- **[Collection: SQL]** Fixed an issue where updating collection settings or syncing fields could unexpectedly change the saved SQL query. ([#11976](https://github.com/nocobase/nocobase/pull/11976))

- **[Flow engine]** Fix association dropdown selects saving the loaded records into the page configuration ([#11923](https://github.com/nocobase/nocobase/pull/11923))

- **[AI employees]** Fixed PostgreSQL overwrite restores failing when restoring MCP clients with the AI plugin enabled. ([#11928](https://github.com/nocobase/nocobase/pull/11928))

- **[Workflow: Approval]** Approval details now fit narrow mobile previews and show the complete processing status and timeline.

