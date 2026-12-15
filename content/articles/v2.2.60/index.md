### 🚀 Improvements

- **[Workflow]** Workflow todos now opens My approvals by default on desktop and mobile when available. The menu order stays the same. ([#12104](https://github.com/nocobase/nocobase/pull/12104))

- **[Data source manager]** In role settings, you can now search collections by name or display name and filter them by permission policy. ([#12106](https://github.com/nocobase/nocobase/pull/12106))

- **[Workflow: Custom action event]** In client-v2, workflow owners can choose which roles can trigger each custom action event. ([#12087](https://github.com/nocobase/nocobase/pull/12087))

### 🐛 Bug Fixes

- **[client-v2]**
  - Fixed a 403 error that users without UI configuration permissions could see when opening a V2 page before the app switcher was configured. ([#12113](https://github.com/nocobase/nocobase/pull/12113))

  - Fixed an issue where dragging child rows to reorder them had no effect after manually expanding a tree table row. ([#12094](https://github.com/nocobase/nocobase/pull/12094))

- **[AI employees]** Fixed an HTTP 400 error when testing or chatting with Claude Opus 5.5 and Sonnet 5.5 through Anthropic. ([#12108](https://github.com/nocobase/nocobase/pull/12108))

- **[Action: Custom request]** Custom requests now automatically include the current user's session token only for relative paths to the current application's API. Absolute URLs require explicit authentication if needed. ([#11997](https://github.com/nocobase/nocobase/pull/11997))

- **[Data source manager]** Long collection names and display names now wrap in the v2 role permissions list. ([#12112](https://github.com/nocobase/nocobase/pull/12112))

- **[Flow engine]** Fixed an issue where custom requests could omit the current popup record ID for users without configuration permissions. ([#12109](https://github.com/nocobase/nocobase/pull/12109))

