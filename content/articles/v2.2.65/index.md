### 🚀 Improvements

- **[Comments (deprecated)]** The plugin manager marks Custom variables and the legacy Comments plugin as deprecated and shows each only in applications where it is enabled. ([#12479](https://github.com/nocobase/nocobase/pull/12479))
Reference: [NocoBase 2.2 release notes](https://www.nocobase.com/blog/2.2.0/)
### 🐛 Bug Fixes

- **[server]** The web API no longer supports installing or updating plugins. Use the CLI for both operations. ([#12489](https://github.com/nocobase/nocobase/pull/12489))
Reference: [Plugin manager API reference](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts)
- **[Authentication]**
  - Classic sign-in now falls back to a local page when the return path is invalid. ([#12560](https://github.com/nocobase/nocobase/pull/12560))

  - Password sign-in now returns a validation message when the account or email field has an invalid type. ([#12562](https://github.com/nocobase/nocobase/pull/12562))

- **[Block: Gantt]** Fixed an issue that prevented users from typing custom column widths in V2 Gantt blocks. ([#12469](https://github.com/nocobase/nocobase/pull/12469))

- **[File manager]** Built-in storage now requires a file for uploads. Editing or copying business fields in a file collection no longer assigns file storage details from the form. ([#12453](https://github.com/nocobase/nocobase/pull/12453))
Reference: [Compatibility notes](#compatibility-notes)
- **[AI employees]** Fixed an “Invalid attachment” error when sending multiple files added one at a time in AI chat. ([#12504](https://github.com/nocobase/nocobase/pull/12504))

- **[Action: Custom request]** Fixed an issue where encrypted environment variables selected in V2 custom request headers, parameters, and bodies could resolve to empty values. ([#12470](https://github.com/nocobase/nocobase/pull/12470))

- **[Workflow: Approval]** For workflows that save data after approval, eligible applicants can again start an approval or save a new draft in the To-do Center without permission to create records directly in the collection.
Reference: [Approval](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/en/workflow/triggers/approval.md)
