# Analytics Events Documentation

This document contains all analytics events tracked in the SikhiToTheMax desktop application.

## Event Structure

All events follow this structure:
- **category**: The category/group of the event
- **action**: The specific event name
- **label**: Additional context/label (optional)
- **value**: The value/data associated with the event (optional)

---

## Analytics Events Table

| Event Name (Action) | Category | When Triggered | Label | Value |
|---------------------|----------|----------------|-------|-------|
| **closed** | changelog | When changelog window is closed | 'changelog' | Time in seconds (duration the changelog was open) |
| **install-restart** | menu | When user clicks "Install and Restart" from update dialog | 'from-update-dialog' | Response value (1 or '1') |
| **check-update** | menu | When user manually checks for updates via menu | - | - |
| **install-restart** | menu | When user clicks "Install and Restart" from menu | - | - |
| **quit** | menu | When user quits the application (Windows) | - | - |
| **guide** | menu | When user opens help guide from menu | - | - |
| **shortcut-legend** | menu | When user opens shortcut legend from menu | - | - |
| **changelog** | menu | When user opens changelog from menu | - | - |
| **donate** | menu | When user clicks donate link from menu | - | - |
| **open_settings** | menu_settings / hamburger_settings | When settings are opened | 'from_presenter_view' or 'not_from_presenter_view' | - |
| **connection** | controller | When controller connection is attempted | 'controller_connection_attempt' | 'Connection Succesfull' or 'Connection Failed' |
| **shabad** | controller | When shabad is sent via controller | 'shabadId' | shabadId (number) |
| **send text** | controller | When text is sent via controller | 'text' | payload.text (string) |
| **bani** | controller | When bani is sent via controller | 'baniId' | baniId (number) |
| **ceremony** | controller | When ceremony is sent via controller | 'ceremonyId' | ceremonyPayload (number) |
| **settings** | controller | When settings are changed via controller | settings.action | settings.value |
| **codePresented** | controller | When sync code is presented on screen (called twice) | 'present code' (first call) | true |
| **connection** | controller | When connection switch is toggled | 'Enabled' or 'Disabled' | - |
| **gurmukhi-keyboard-open** | search | When Gurmukhi keyboard is toggled | - | 'open' or 'close' |
| **load-more-search-results** | search | When more search results are loaded | - | rows.length (number) |
| **open-first-result** | search | When first search result is opened | - | searchQuery (string) |
| **voice-search** | search | When voice search recording is stopped | 'stop-recording' | - |
| **voice-search** | search | When voice search transcript is successful | 'transcript-success' | data.transcriptInitials |
| **voice-search** | search | When voice search transcript fails | 'transcript-error' | data.message |
| **voice-search** | search | When voice search network error occurs | 'network-error' | error.message |
| **voice-search** | search | When voice search recording starts | 'start-recording' | - |
| **voice-search** | search | When microphone permission error occurs | error.name | error.message |
| **remove-filter** | search | When a filter is removed (writer, raag, or source) | 'writer', 'raag', or 'source' | currentWriter/currentRaag/currentSource |
| **set-filter** | search | When a filter is set (writer, raag, or source) | 'writer', 'raag', or 'source' | event.target.value |
| **physical keyboard search** | search | When user blurs from search input box | - | searchQuery (string) |
| **language** | search | When search language is changed | - | event.target.value ('en' or 'gr') |
| **search-type** | search | When search type is changed | - | event.target.value |
| **search-option** | search | When search option checkbox is changed | - | event.target.value |
| **gurmukhi keyboard search** | search | When Gurmukhi keyboard key is clicked | searchType | query (string) |
| **initialize** | chromecast | When Chromecast API is initialized | - | - |
| **start** | chromecast | When Chromecast session starts | - | - |
| **stop** | chromecast | When Chromecast session stops | - | - |
| **random-shabad** | display | When random shabad is opened | 'shabadId' | randomId (number) |
| **hukamnama** | display | When daily hukamnama is opened | 'shabadId' | hukamId (number) |
| **waheguru-slide** | display | When Waheguru slide is displayed | 'Opened from: {openedFrom}' | - |
| **moool-mantra-slide** | display | When Mool Mantra slide is displayed | 'Opened from: {openedFrom}' | - |
| **empty-slide** | display | When blank/empty slide is displayed | 'Opened from: {openedFrom}' | - |
| **announcement-slide** | display | When Gurmukhi keyboard is toggled in announcement | 'announcement-in-gurmukhi' | isGurmukhi (boolean) |
| **announcement-slide** | display | When announcement is added | 'announcement-content' | inputRef.current.value (string) |
| **dhanguru-slide** | display | When Dhan Guru slide is added | 'Dhan guru slide' | e.target.value or e (string) |
| **changed** | workspace | When workspace is changed | workspace name | - |
| **bani** | sundar-gutka | When a bani is loaded from Sundar Gutka | - | baniId (number) |
| **theme** | ceremony | When a ceremony theme is selected | parsedTheme.key | currentCeremony (number) |
| **anand-sahib-bhog** | ceremony | When Anand Sahib Bhog ceremony is displayed | 'Opened from: {openedFrom}' | - |
| **syncStarted** | sync | When sync/remote connection is started | - | - |
| **syncStopped** | sync | When sync/remote connection is stopped | - | - |
| **lockScreen** | sync | When lock screen button is clicked | 'lockScreen button clicked' | - |
| **error** | sync | When sync connection error occurs | - | error object |
| **{i18n.t('TOOLBAR.SYNC_CONTROLLER.CODE_ERR')}** | sync | When sync code error occurs | 'error' | - |
| **apply-theme** | theme | When a theme is applied | 'custom' or 'default' | themeInstance.key (if default) or '' (if custom) |
| **change theme** | Theme | When overlay theme is changed | 'theme name' | e.currentTarget.dataset.themeName |
| **{userSettingsActions[stateFunction]}** | setting | When a setting is changed via input | value | - |
| **{userSettingsActions[stateFunction]}** | setting | When a setting is changed via checkbox | value | - |
| **Add** | Favourite Shabad | When a shabad is added to favorites | 'shabadId' | shabadId (number) |
| **Remove** | Favourite Shabad | When a shabad is removed from favorites | 'shabadId' | shabadId (number) |
| **set-tab** | Misc | When a misc tab is set (History, Favorite, Others) | tabName | - |
| **set-tab** | Misc | When a tab is opened from shortcut tray | tabName | 'openedFromShortcutTray' |
| **toggleTray** | shortcutTray | When shortcut tray is toggled | 'openTray' or 'closeTray' | - |
| **Login** | User Authentication | When user clicks login button | 'Login' | 'logged in' |
| **Logout** | User Authentication | When user clicks logout button | 'Logout' | 'logged out' |

---

## Notes

1. Some events are triggered multiple times with different parameters (e.g., `codePresented` is called twice).
2. The `value` field can contain various data types: strings, numbers, booleans, or objects.
3. Some events use i18n translation keys for labels/values, which may vary based on language settings.
4. Events are only sent when the application is online (checked via `isOnline()`).
5. The analytics system uses Aptabase for event tracking.

---

## File Locations

- Analytics class: `analytics.js`
- Main app initialization: `app.js`
- Most event tracking: Various component files in `www/main/`

