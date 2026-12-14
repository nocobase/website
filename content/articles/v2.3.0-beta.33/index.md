### 🎉 New Features

- **[client-v2]** Mobile pages now support a Settings block where users can switch between available roles and sign out. ([#11952](https://github.com/nocobase/nocobase/pull/11952))
Reference: [Mobile layout](https://docs.nocobase.com/en/interface-builder/ui-layout/mobile)
### 🚀 Improvements

- **[undefined]** Skip the client docs deploy step on pull requests from forks instead of failing the check ([#10497](https://github.com/nocobase/nocobase/pull/10497))

- **[client]** The client now supports Persian, and European Portuguese is available across the client and many plugins. Traditional Chinese, Korean, Japanese and French screens show more localized labels and messages. ([#12062](https://github.com/nocobase/nocobase/pull/12062))
Reference: [Locale index](https://github.com/nocobase/nocobase/blob/374755fbe2f190cee41a0f5fc2bf47c28b7510f4/locales/README.md)
- **[Collection: Connect to foreign data (FDW) (deprecated)]** The FDW collection plugin is deprecated and appears in the plugin manager only where it is already enabled. ([#11974](https://github.com/nocobase/nocobase/pull/11974))
Reference: [FDW](https://docs.nocobase.com/handbook/collection-fdw)
- **[AI employees]** Japanese users see fewer English labels and clearer prompts in AI chats, workflows, forms and settings. ([#12060](https://github.com/nocobase/nocobase/pull/12060))

- **[AI: Knowledge base]**
  - Japanese users can read knowledge base settings and see that removing members only affects the selected space.

  - Added European Portuguese translations for commercial plugin settings and messages and filled gaps in the Korean interface.

- **[Workflow: Webhook]** Added European Portuguese translations for workflow webhooks.

- **[Workflow: Subflow]** Added European Portuguese translations for subflows.

- **[Migration manager]**
  - Added European Portuguese translations for migration management and filled gaps in the Korean interface.

  - Japanese users can review migration prerequisites, backup warnings and missing plugins in their language.

- **[File storage: S3(Pro)]** Added European Portuguese translations for S3 storage settings and filled gaps in the Korean interface.

- **[Template print]** Added European Portuguese translations for template printing and filled gaps in the Korean interface.

- **[Auth: OIDC]** Added European Portuguese translations for OIDC sign-in and filled gaps in the Korean interface.

- **[Record history]**
  - Record history settings and the multiline snapshot synchronization warning are now available in Japanese.

  - Added European Portuguese translations for record history.

- **[Workflow: Approval]**
  - Approval forms, task cards and interface migration prompts now have clearer Japanese instructions.

  - Added European Portuguese translations for workflow approvals and filled gaps in the Korean interface.

- **[Data source: External Oracle]** Added European Portuguese translations for Oracle data sources.

- **[Audit logs]** Added European Portuguese translations for audit logs.

- **[Email manager]**
  - Added European Portuguese translations for email management and filled gaps in the Korean interface.

  - Japanese users can more easily identify sender addresses, check alias availability and follow mail sync progress.

- **[App supervisor]** Application management, database options and sign-in settings now have Japanese guidance.

- **[Auth: OAuth2]** OAuth2 sign-in, sign-out and redirect settings now have Japanese labels and guidance.

- **[WeCom]** Added European Portuguese translations for WeCom sign-in and filled gaps in the Korean interface.

- **[DingTalk]**
  - DingTalk sign-in settings and notification card options now have Japanese labels and guidance.

  - Added European Portuguese translations for DingTalk sign-in.

- **[Auth: LDAP]** Added European Portuguese translations for LDAP sign-in and filled gaps in the Korean interface.

- **[Feishu / Lark]** Feishu and Lark sign-in, callback settings and message options now have Japanese translations.

### 🐛 Bug Fixes

- **[acl]**
  - Fixed missing actions under Full permissions when a role inherits permissions on one collection and has individual permissions on another. ([#12005](https://github.com/nocobase/nocobase/pull/12005))
Reference: [Role union](https://docs.nocobase.com/users-permissions/acl/union)
  - Fixed an issue where clearing all writable fields for Create could still allow values to be saved, including under Full permissions. ([#12041](https://github.com/nocobase/nocobase/pull/12041))
Reference: [Role union](https://docs.nocobase.com/users-permissions/acl/union)
- **[client]** The iframe payment permission tooltip now explains that blocking access to the Payment Request API causes a SecurityError. ([#12065](https://github.com/nocobase/nocobase/pull/12065))

- **[Data source: Main]** Fixed an issue that allowed unrelated collections to be selected when viewing or editing inherited records. Clients can omit the target collection or provide a valid name. Empty or conflicting values are rejected. ([#12044](https://github.com/nocobase/nocobase/pull/12044))

- **[AI employees]** Fixed PostgreSQL overwrite restores failing when restoring MCP clients with the AI plugin enabled. ([#11928](https://github.com/nocobase/nocobase/pull/11928))

- **[Block: Comment]** Korean screens now consistently display “작업” for the Actions label, including in AI settings. ([#12064](https://github.com/nocobase/nocobase/pull/12064))

- **[Office File Previewer]** You can now open the current Office attachment in a new window from the V2 preview. ([#12001](https://github.com/nocobase/nocobase/pull/12001))

- **[Workflow]** The modern mobile tab bar now supports workflow todos, with a pending count and separate views for pending and completed approvals. ([#11927](https://github.com/nocobase/nocobase/pull/11927))

- **[Collection: SQL]** Fixed an issue where updating collection settings or syncing fields could unexpectedly change the saved SQL query. ([#11976](https://github.com/nocobase/nocobase/pull/11976))

- **[Users]** Fixed how records track their creator and last editor while preserving user assignments in automated workflows. ([#11978](https://github.com/nocobase/nocobase/pull/11978))

- **[File manager]** Fixed uploads and signed downloads for Aliyun OSS buckets that require V4 signatures. ([#12040](https://github.com/nocobase/nocobase/pull/12040))
Reference: [OSS V4 migration guide](https://www.alibabacloud.com/help/en/oss/developer-reference/guidelines-for-upgrading-v1-signatures-to-v4-signatures)
- **[Flow engine]** Fix association dropdown selects saving the loaded records into the page configuration ([#11923](https://github.com/nocobase/nocobase/pull/11923))

- **[UI templates]** Fixed an issue that prevented users from navigating past the first page of block and popup templates. ([#12000](https://github.com/nocobase/nocobase/pull/12000))

- **[Data source manager]**
  - Simplified Chinese ([#12006](https://github.com/nocobase/nocobase/pull/12006))

  - Main ([#12003](https://github.com/nocobase/nocobase/pull/12003))

- **[Block: template (deprecated)]** Inherited template (v1) management now respects the role's template permission. Opening and editing a template layout requires interface configuration permission. ([#11993](https://github.com/nocobase/nocobase/pull/11993))

- **[Deprecated, do not use!]** The Actions label in multi-app and version control now appears as “작업” in Korean.

- **[Collection field: Encryption]** Fixed collection workflows triggering on an unchanged encrypted field when a record was updated.

- **[Workflow: Approval]**
  - Fixed an issue where saving an approval node cleared the assignee scopes for delegation and adding approvers.

  - Improved deletion performance for approval workflows with large initiator lists.

  - Approval details now fit narrow mobile previews and show the complete processing status and timeline.

- **[Email manager]** The Actions label in email management now appears as “작업” in Korean.

