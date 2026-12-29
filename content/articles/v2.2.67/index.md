### 🚀 Improvements

- **[ai]** AI now reads text in grouped PPTX shapes and places speaker notes with the correct slides. ([#12633](https://github.com/nocobase/nocobase/pull/12633))

### 🐛 Bug Fixes

- **[database]** Updated the MariaDB connector to 3.5.6 while preserving numeric field values and the IDs used to link records after bulk inserts. ([#12651](https://github.com/nocobase/nocobase/pull/12651))

- **[UI layout]** Fixed an issue where the mobile layout opened in desktop preview on unfolded phones and tablets. ([#12670](https://github.com/nocobase/nocobase/pull/12670))

- **[AI employees]** Restricted signed-in users' AI conversation access to the conversation actions scoped to their own records, preventing generic actions such as export from exposing other users' conversations. ([#12615](https://github.com/nocobase/nocobase/pull/12615))

- **[Workflow: Custom action event]** Fixed an issue where custom action events could add user nicknames, record titles and plain role or field labels to the translation list. ([#12652](https://github.com/nocobase/nocobase/pull/12652))

- **[License settings]** Validating a license and submitting a license key through the settings API now require the License settings permission. ([#12611](https://github.com/nocobase/nocobase/pull/12611))

- **[File manager]** File collections now reject `firstOrCreate` and `updateOrCreate` with HTTP 400. Regular collections with attachment fields still support both actions. ([#12609](https://github.com/nocobase/nocobase/pull/12609))
Reference: [Compatibility notes](#compatibility)
