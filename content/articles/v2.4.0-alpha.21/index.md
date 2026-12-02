### 🚀 Improvements

- **[undefined]**
  - Ask follow-up questions in the v2 documentation assistant and open supporting articles directly from an answer. ([#11833](https://github.com/nocobase/nocobase/pull/11833))
Reference: [Documentation assistant setup](https://github.com/nocobase/nocobase/blob/feat/docs-ai-v2-followups/docs/README.md#documentation-ai-assistant)
  - Improve Turkish client localization. ([#10611](https://github.com/nocobase/nocobase/pull/10611))

  - The Attachment field guide now identifies the field as deprecated in every language and clarifies that the creation steps apply to the legacy interface. ([#11736](https://github.com/nocobase/nocobase/pull/11736))
Reference: [Attachment](https://nocode.docs.nocobase.com/data-sources/file-manager/field-attachment)
### 🐛 Bug Fixes

- **[client]**
  - The client now shows 25 interface labels in Turkish and correctly displays “Tag” as “タグ” in Japanese. ([#11800](https://github.com/nocobase/nocobase/pull/11800))

  - On classic pages, record picker columns now consistently show the current tree node's title when configured and reopened. ([#11703](https://github.com/nocobase/nocobase/pull/11703))

  - The legacy plugin manager now hides the Add & Update button and the Update action on plugin cards. ([#11789](https://github.com/nocobase/nocobase/pull/11789))

- **[undefined]** The Japanese interface now displays “Tag” as 「タグ」. ([#11790](https://github.com/nocobase/nocobase/pull/11790))

- **[client-v2]**
  - The JS field picker in a table now hides the built-in child relationship of a tree collection, matching the regular field picker. ([#11730](https://github.com/nocobase/nocobase/pull/11730))

  - The admin home page and nested menu groups now open the first visible page. Parent groups stay visible when a linkage rule hides a child page. ([#11746](https://github.com/nocobase/nocobase/pull/11746))

- **[server]** WebSocket connections can continue receiving valid messages after an invalid message is discarded. ([#11714](https://github.com/nocobase/nocobase/pull/11714))

- **[Backup manager]** PostgreSQL restores now report an incompatible pg_dump before extracting the archive or changing data. ([#11727](https://github.com/nocobase/nocobase/pull/11727))

- **[AI employees]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface. ([#11797](https://github.com/nocobase/nocobase/pull/11797))

- **[Action: Import records]** Excel imports now use the permitted workbook columns and collection defaults. The `rowDefaultValues` importer option has been removed. ([#11731](https://github.com/nocobase/nocobase/pull/11731))

- **[Authentication]** Fixed an issue where users could be sent back to sign-in immediately after signing in with WeCom. ([#11617](https://github.com/nocobase/nocobase/pull/11617))

- **[Collection: Tree]** Fixed an issue where moving a menu or another tree node could cause unrelated entries to disappear from the tree. ([#11732](https://github.com/nocobase/nocobase/pull/11732))

- **[Data visualization]** Match chart date-only filters to the selected calendar day. ([#11430](https://github.com/nocobase/nocobase/pull/11430))

- **[Data source: Main]** New UUID foreign keys created for relationships now stay empty when an optional relation is omitted. ([#11796](https://github.com/nocobase/nocobase/pull/11796))

- **[Action: Import records Pro]** Pro Excel imports no longer accept the `rowDefaultValues` option in synchronous mode, including when auto mode selects synchronous processing.

- **[AI: Knowledge base]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Workflow: Subflow]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Migration manager]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[File storage: S3(Pro)]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Template print]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Auth: OIDC]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Record history]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Data source: External Oracle]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Workflow: Approval]**
  - Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

  - Fixed an issue where existing attachments could fail to display when opening an approval form in the v2 interface.

  - Association fields now open their quick-create popup above the approval form when processing a task from Related approvals.

- **[Audit logs]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

- **[Email manager]** Plugin translations are aligned with the central catalog, preserving updated wording and labels used by the interface.

