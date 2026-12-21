### 🚀 Improvements

- **[client]** In the classic client, **Add menu item** now offers a single **Page** option that creates a v2 page. ([#12351](https://github.com/nocobase/nocobase/pull/12351))

- **[Workflow]**
  - Improved loading times for workflow execution history by indexing `executions(key, id)`, narrowing `executions:list` to non-JSON scalar fields, removing unnecessary `appends[]=workflow` on canvas history, and skipping redundant count queries in the execution switcher. ([#12232](https://github.com/nocobase/nocobase/pull/12232))

  - Workflow todos now opens My approvals by default on desktop and mobile when available. The menu order stays the same. ([#12104](https://github.com/nocobase/nocobase/pull/12104))

- **[Data source manager]** In role settings, you can now search collections by name or display name and filter them by permission policy. ([#12106](https://github.com/nocobase/nocobase/pull/12106))

- **[Workflow: Custom action event]** In client-v2, workflow owners can choose which roles can trigger each custom action event. ([#12087](https://github.com/nocobase/nocobase/pull/12087))

### 🐛 Bug Fixes

- **[client]**
  - Classic now hides empty settings groups and opens the first accessible tab without leaving the settings home blank. ([#12376](https://github.com/nocobase/nocobase/pull/12376))

  - Updated the LiquidJS template engine bundled with Flow Engine to address CVE-2026-45618. ([#12147](https://github.com/nocobase/nocobase/pull/12147))

- **[client-v2]**
  - Fixed an issue that prevented configuring blocks in subtable popups on approval forms when the global UI editor was off. ([#12233](https://github.com/nocobase/nocobase/pull/12233))

  - V2 URL pickers now hide encrypted environment variables for Link buttons, event flow navigation, redirects after submission, Iframes and custom requests. The same rule applies to query parameters for links, navigation and Iframes. ([#12182](https://github.com/nocobase/nocobase/pull/12182))

  - Fixed an issue where dragging child rows to reorder them had no effect after manually expanding a tree table row. ([#12094](https://github.com/nocobase/nocobase/pull/12094))

  - Fixed a 403 error that users without UI configuration permissions could see when opening a V2 page before the app switcher was configured. ([#12113](https://github.com/nocobase/nocobase/pull/12113))

- **[cache]** Fixed excessive Redis cache connections and an application crash that could occur when Redis disconnected a cache client. ([#12260](https://github.com/nocobase/nocobase/pull/12260))

- **[Access control]**
  - Fixed settings group checkboxes and saved tab permissions getting out of sync in Classic and V2. ([#12387](https://github.com/nocobase/nocobase/pull/12387))

  - Classic and V2 now keep settings group checkboxes in sync with their tabs, including when tabs are restored individually. ([#12377](https://github.com/nocobase/nocobase/pull/12377))

  - Selecting or clearing all plugin settings no longer changes permission to install, activate or disable plugins. ([#12371](https://github.com/nocobase/nocobase/pull/12371))

  - Fixed an issue where administrators could not restore data source access after upgrading with plugin configuration disabled for a role. ([#12366](https://github.com/nocobase/nocobase/pull/12366))

  - Fixed duplicate migration management switches in Classic when the tabs share one permission. ([#12358](https://github.com/nocobase/nocobase/pull/12358))

  - Classic and V2 now share one UI templates permission. Upgrades use the main switch from the previous version for all template types, including Classic reference and inherited templates. ([#12357](https://github.com/nocobase/nocobase/pull/12357))

  - Fixed an issue where disabling reference template management in a role did not take effect for template changes. ([#12356](https://github.com/nocobase/nocobase/pull/12356))

  - Fixed an issue where clearing all system permissions in Classic could leave Mobile enabled in V2 when the legacy mobile menu was unavailable. ([#12353](https://github.com/nocobase/nocobase/pull/12353))

  - Classic and V2 now show one Verification permission. Upgrades remove obsolete permission entries while preserving existing access to verifier settings. ([#12352](https://github.com/nocobase/nocobase/pull/12352))

  - Fixed Select all in the classic role editor when plugins are disabled or Plugin manager is unchecked. Returning to a role and changing a system switch now preserves the latest choice even when an earlier refresh is delayed. ([#12342](https://github.com/nocobase/nocobase/pull/12342))

  - Upgrades now clear obsolete role settings for the retired mobile client (`/mobile`) while preserving current mobile permissions. ([#12349](https://github.com/nocobase/nocobase/pull/12349))

  - Fixed backup permissions so the list and settings can be controlled separately. Disabling Backup manager now blocks both tabs. ([#12340](https://github.com/nocobase/nocobase/pull/12340))

  - Fixed the file manager settings page remaining visible after storage management was disabled. ([#12317](https://github.com/nocobase/nocobase/pull/12317))

  - Fixed the API keys page staying hidden after access was restored and old API keys settings interfering with bulk permission changes. ([#12315](https://github.com/nocobase/nocobase/pull/12315))

  - Fixed a missing AI employees permission in V2 and made employee management respect the same permission in both clients. ([#12323](https://github.com/nocobase/nocobase/pull/12323))

  - Fixed the map settings entry remaining visible after access was disabled. ([#12316](https://github.com/nocobase/nocobase/pull/12316))

  - Fixed the Locale tester settings page staying hidden or remaining visible after changing its permission in another client. ([#12339](https://github.com/nocobase/nocobase/pull/12339))

  - Fixed inconsistent access to the public forms list and configuration page. ([#12319](https://github.com/nocobase/nocobase/pull/12319))

  - Fixed system permission changes overwriting other settings on the same role. ([#12305](https://github.com/nocobase/nocobase/pull/12305))

  - Fixed inconsistent variables and secrets settings permissions across classic and V2. ([#12321](https://github.com/nocobase/nocobase/pull/12321))

  - Fixed data source settings access in classic and V2, including roles that could not regain access after plugin configuration was turned back on. ([#12322](https://github.com/nocobase/nocobase/pull/12322))

  - Fixed inconsistent route management permissions in classic and V2. The Routes switch now controls both management tabs. ([#12341](https://github.com/nocobase/nocobase/pull/12341))

  - Fixed log access not following the log settings permission. ([#12320](https://github.com/nocobase/nocobase/pull/12320))

  - Fixed changes to route permissions in one layout affecting assignments in other layouts. ([#12304](https://github.com/nocobase/nocobase/pull/12304))

  - Fixed an issue in V2 where disabling a child permission made its parent appear unchecked and could cause a click on the parent to re-enable excluded permissions. ([#12333](https://github.com/nocobase/nocobase/pull/12333))

  - Fixed the localization settings entry remaining visible after access was disabled. ([#12318](https://github.com/nocobase/nocobase/pull/12318))

- **[AI employees]**
  - Removed the retired AI data source settings and fixed inconsistent role selections when switching between Classic and V2. ([#12355](https://github.com/nocobase/nocobase/pull/12355))
Reference: [Built-in tables](https://github.com/nocobase/nocobase/blob/fix/acl-retire-ai-datasource-permission/docs/docs/en/ops-management/migration-manager/built-in-tables.md)
  - Fixed an issue where clearing the AI settings permission in Classic or V2 still allowed users to view and change AI settings. ([#12335](https://github.com/nocobase/nocobase/pull/12335))

  - Updated AI documentation search and its XML parser, reduced the AI plugin size and retained TypeScript 5.1 compatibility. ([#12185](https://github.com/nocobase/nocobase/pull/12185))

  - Fixed an HTTP 400 error when testing or chatting with Claude Opus 5.5 and Sonnet 5.5 through Anthropic. ([#12108](https://github.com/nocobase/nocobase/pull/12108))

  - Users can now view details only for their own AI chats and for workflow tasks assigned to them. ([#12128](https://github.com/nocobase/nocobase/pull/12128))

- **[Block: iframe]** The Iframe HTML editor now hides the Variables and secrets group. You can still insert record fields and other supported variables. ([#12282](https://github.com/nocobase/nocobase/pull/12282))

- **[Collection: SQL]** SQL collections now check for additional restricted keywords during preview and save, including matches in identifiers, text and comments. ([#12190](https://github.com/nocobase/nocobase/pull/12190))

- **[Departments]** Fixed missing department information and member counts after selecting a user from search in department settings. ([#12264](https://github.com/nocobase/nocobase/pull/12264))

- **[Custom variables]** New aggregate variables can be created and selected only in menu and page tab badge editors. Existing references elsewhere continue to work. ([#12174](https://github.com/nocobase/nocobase/pull/12174))

- **[File manager]**
  - Updated the AWS SDK for S3 storage and preserved multipart uploads and accurate file sizes for streamed files. ([#12183](https://github.com/nocobase/nocobase/pull/12183))

  - Updated Tencent COS storage to SDK 3.0.0. Custom endpoints must use a bucket-specific domain with path-style access disabled. ([#12184](https://github.com/nocobase/nocobase/pull/12184))

  - Fixed missing text and images in previews of some scanned PDFs. ([#12133](https://github.com/nocobase/nocobase/pull/12133))

- **[API documentation]** Access to the Swagger document list and schemas now follows the role’s API documentation permission. ([#12171](https://github.com/nocobase/nocobase/pull/12171))
Reference: [API documentation](https://docs.nocobase.com/en/integration/api-doc/)
- **[Action: Custom request]** Custom requests now automatically include the current user's session token only for relative paths to the current application's API. Absolute URLs require explicit authentication if needed. ([#11997](https://github.com/nocobase/nocobase/pull/11997))

- **[Flow engine]** Fixed an issue where custom requests could omit the current popup record ID for users without configuration permissions. ([#12109](https://github.com/nocobase/nocobase/pull/12109))

- **[Data source manager]** Long collection names and display names now wrap in the v2 role permissions list. ([#12112](https://github.com/nocobase/nocobase/pull/12112))

- **[Version control]** Separated version list and settings access. Turning off Version control now blocks both, and the topbar loads only the shortcut.

- **[Multi-space]** Fixed an issue where turning off space management for a role did not fully apply to space management actions.

- **[Migration manager]** Unified access to migration lists, rules and logs under the Migration manager permission.

- **[File storage: S3(Pro)]**
  - S3 Pro storage settings now let you choose between access keys and automatic AWS credentials, including IAM roles.

  - Updated the AWS SDK for S3 Pro and preserved multipart uploads and accurate file sizes for streamed files.

