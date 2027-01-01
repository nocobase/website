### 🐛 Bug Fixes

- **[client-v2]** Removed the Field linkage rules option from V2 subform settings. It remains available on create and edit forms. ([#12672](https://github.com/nocobase/nocobase/pull/12672))
Reference: [Subform guide](https://github.com/nocobase/nocobase/blob/main/docs/docs/en/interface-builder/fields/specific/sub-form.md#linkage-rules) (still describes the removed option)
- **[auth]** Fixed a startup error when loading authentication on Node.js 25 and later. ([#12759](https://github.com/nocobase/nocobase/pull/12759))

- **[Backup manager]** Fixed an issue that could cause Backup Manager to hang while extracting a backup during restore. ([#12757](https://github.com/nocobase/nocobase/pull/12757))

- **[Data source manager]** Fixed an issue where other nodes could retain role permissions and report a sync error after a collection was deleted. ([#12750](https://github.com/nocobase/nocobase/pull/12750))

- **[AI employees]**
  - MCP settings accept HTTP and SSE for remote services. File-managed Stdio servers support `$env` variables. Legacy Stdio servers are disabled on upgrade and need manual activation after migration. ([#12668](https://github.com/nocobase/nocobase/pull/12668))
Reference: [MCP integration](https://github.com/nocobase/nocobase/blob/a445f2a6750d24d38a133c92ebfc3042d9251c47/docs/docs/en/ai-employees/features/mcp.md)
  - AI employees now check both employee assignments and task settings when loading specialist or custom skills and using their tools. ([#12665](https://github.com/nocobase/nocobase/pull/12665))

  - Fixed an issue where AI chat history queries could return unrelated user profiles and internal AI employee settings. ([#12673](https://github.com/nocobase/nocobase/pull/12673))

  - The deprecated Orin AI employee and its data modeling tools have been removed. General data query and metadata skills remain available. ([#12666](https://github.com/nocobase/nocobase/pull/12666))
Reference: [Quick start](https://github.com/nocobase/nocobase/blob/45015f413fe277d566f7b3024a84654af66df6ff/docs/docs/en/ai-employees/quick-start.md) · [Skills](https://github.com/nocobase/nocobase/blob/45015f413fe277d566f7b3024a84654af66df6ff/docs/docs/en/ai-employees/features/skills.md)
- **[Workflow: Approval]** Fixed an issue where read-only approval forms showed only the related record titles and hid other fields in subforms and subform lists.

