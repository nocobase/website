### 🚀 Improvements

- **[Workflow]** Improved loading times for workflow execution history by indexing `executions(key, id)`, narrowing `executions:list` to non-JSON scalar fields, removing unnecessary `appends[]=workflow` on canvas history, and skipping redundant count queries in the execution switcher. ([#12232](https://github.com/nocobase/nocobase/pull/12232))

### 🐛 Bug Fixes

- **[client-v2]** Fixed an issue that prevented configuring blocks in subtable popups on approval forms when the global UI editor was off. ([#12233](https://github.com/nocobase/nocobase/pull/12233))

- **[cache]** Fixed excessive Redis cache connections and an application crash that could occur when Redis disconnected a cache client. ([#12260](https://github.com/nocobase/nocobase/pull/12260))

- **[Custom variables]** New aggregate variables can be created and selected only in menu and page tab badge editors. Existing references elsewhere continue to work. ([#12174](https://github.com/nocobase/nocobase/pull/12174))

- **[Collection: SQL]** SQL collections now check for additional restricted keywords during preview and save, including matches in identifiers, text and comments. ([#12190](https://github.com/nocobase/nocobase/pull/12190))

- **[Departments]** Fixed missing department information and member counts after selecting a user from search in department settings. ([#12264](https://github.com/nocobase/nocobase/pull/12264))

