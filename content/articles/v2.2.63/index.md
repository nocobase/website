### 🐛 Bug Fixes

- **[client]** Classic now hides empty settings groups and opens the first accessible tab without leaving the settings home blank. ([#12376](https://github.com/nocobase/nocobase/pull/12376))

- **[Access control]**
  - Fixed settings group checkboxes and saved tab permissions getting out of sync in Classic and V2. ([#12387](https://github.com/nocobase/nocobase/pull/12387))

  - Upgrades now clear obsolete role settings for the retired mobile client (`/mobile`) while preserving current mobile permissions. ([#12349](https://github.com/nocobase/nocobase/pull/12349))

  - Fixed Select all in the classic role editor when plugins are disabled or Plugin manager is unchecked. Returning to a role and changing a system switch now preserves the latest choice even when an earlier refresh is delayed. ([#12342](https://github.com/nocobase/nocobase/pull/12342))

  - Fixed an issue where administrators could not restore data source access after upgrading with plugin configuration disabled for a role. ([#12366](https://github.com/nocobase/nocobase/pull/12366))

  - Fixed an issue where disabling reference template management in a role did not take effect for template changes. ([#12356](https://github.com/nocobase/nocobase/pull/12356))

  - Classic and V2 now keep settings group checkboxes in sync with their tabs, including when tabs are restored individually. ([#12377](https://github.com/nocobase/nocobase/pull/12377))

  - Fixed backup permissions so the list and settings can be controlled separately. Disabling Backup manager now blocks both tabs. ([#12340](https://github.com/nocobase/nocobase/pull/12340))

  - Selecting or clearing all plugin settings no longer changes permission to install, activate or disable plugins. ([#12371](https://github.com/nocobase/nocobase/pull/12371))

  - Fixed an issue where clearing all system permissions in Classic could leave Mobile enabled in V2 when the legacy mobile menu was unavailable. ([#12353](https://github.com/nocobase/nocobase/pull/12353))

  - Fixed data source settings access in classic and V2, including roles that could not regain access after plugin configuration was turned back on. ([#12322](https://github.com/nocobase/nocobase/pull/12322))

  - Classic and V2 now share one UI templates permission. Upgrades use the main switch from the previous version for all template types, including Classic reference and inherited templates. ([#12357](https://github.com/nocobase/nocobase/pull/12357))

  - Fixed changes to route permissions in one layout affecting assignments in other layouts. ([#12304](https://github.com/nocobase/nocobase/pull/12304))

  - Fixed duplicate migration management switches in Classic when the tabs share one permission. ([#12358](https://github.com/nocobase/nocobase/pull/12358))

  - Fixed the Locale tester settings page staying hidden or remaining visible after changing its permission in another client. ([#12339](https://github.com/nocobase/nocobase/pull/12339))

  - Fixed inconsistent route management permissions in classic and V2. The Routes switch now controls both management tabs. ([#12341](https://github.com/nocobase/nocobase/pull/12341))

  - Fixed a missing AI employees permission in V2 and made employee management respect the same permission in both clients. ([#12323](https://github.com/nocobase/nocobase/pull/12323))

  - Classic and V2 now show one Verification permission. Upgrades remove obsolete permission entries while preserving existing access to verifier settings. ([#12352](https://github.com/nocobase/nocobase/pull/12352))

  - Fixed the map settings entry remaining visible after access was disabled. ([#12316](https://github.com/nocobase/nocobase/pull/12316))

  - Fixed inconsistent variables and secrets settings permissions across classic and V2. ([#12321](https://github.com/nocobase/nocobase/pull/12321))

  - Fixed the API keys page staying hidden after access was restored and old API keys settings interfering with bulk permission changes. ([#12315](https://github.com/nocobase/nocobase/pull/12315))

  - Fixed log access not following the log settings permission. ([#12320](https://github.com/nocobase/nocobase/pull/12320))

  - Fixed system permission changes overwriting other settings on the same role. ([#12305](https://github.com/nocobase/nocobase/pull/12305))

  - Fixed the localization settings entry remaining visible after access was disabled. ([#12318](https://github.com/nocobase/nocobase/pull/12318))

  - Fixed an issue in V2 where disabling a child permission made its parent appear unchecked and could cause a click on the parent to re-enable excluded permissions. ([#12333](https://github.com/nocobase/nocobase/pull/12333))

  - Fixed the file manager settings page remaining visible after storage management was disabled. ([#12317](https://github.com/nocobase/nocobase/pull/12317))

  - Fixed inconsistent access to the public forms list and configuration page. ([#12319](https://github.com/nocobase/nocobase/pull/12319))

- **[AI employees]**
  - Removed the retired AI data source settings and fixed inconsistent role selections when switching between Classic and V2. ([#12355](https://github.com/nocobase/nocobase/pull/12355))
Reference: [Built-in tables](https://github.com/nocobase/nocobase/blob/fix/acl-retire-ai-datasource-permission/docs/docs/en/ops-management/migration-manager/built-in-tables.md)
  - Fixed an issue where clearing the AI settings permission in Classic or V2 still allowed users to view and change AI settings. ([#12335](https://github.com/nocobase/nocobase/pull/12335))

- **[Block: iframe]** The Iframe HTML editor now hides the Variables and secrets group. You can still insert record fields and other supported variables. ([#12282](https://github.com/nocobase/nocobase/pull/12282))

- **[Multi-space]** Fixed an issue where turning off space management for a role did not fully apply to space management actions.

- **[Version control]** Separated version list and settings access. Turning off Version control now blocks both, and the topbar loads only the shortcut.

- **[Migration manager]** Unified access to migration lists, rules and logs under the Migration manager permission.

