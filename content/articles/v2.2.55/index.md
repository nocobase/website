### 🎉 New Features

- **[Notification: In-app message]** Mobile layouts can now include a Message tab with an unread badge, channel filters, and links to message details. ([#11838](https://github.com/nocobase/nocobase/pull/11838))
Reference: [Mobile messages](https://github.com/nocobase/nocobase/blob/feat/mobile-layout-inbox/packages/plugins/%40nocobase/plugin-ui-layout/README.md#mobile-messages)
- **[Auth: OIDC]** Administrators can enable account selection at sign-in for individual OIDC authenticators.

### 🚀 Improvements

- **[Flow engine]** Improved the performance of copying UI model trees, including forms and detail pages in approval workflow versions. ([#11841](https://github.com/nocobase/nocobase/pull/11841))

### 🐛 Bug Fixes

- **[client-v2]** Details blocks now keep the same space between visible action buttons and fields when the UI editor is closed. ([#11846](https://github.com/nocobase/nocobase/pull/11846))

- **[Workflow]** Copying a workflow or creating a new version now shows a blocking loading dialog when the operation takes longer than one second. ([#11840](https://github.com/nocobase/nocobase/pull/11840))

- **[Workflow: Approval]** Fixed an empty user picker when delegating an approval or adding an assignee with a “Query users” condition.

