## 1.1.0 [10-26-2017] [Beta Internal]
- Updated for LilToneMatrix.

## 1.0.28 [06-14-2017] [Internal]
- Update Key.

## 1.0.27 [05-19-2017] [Internal]

- Code/Library inline with LGB/Remix.

## 1.0.26 [04-27-2017] [Internal]

- Code inline with Remix 0.9.6 (updated core).

## 1.0.25 [04-20-2017] [Internal]

- Updated key.
- Changed - File format for up coming app (does not affect existing library items).
- Fixed - Creating machine from preset was not restoring it's patch values for use in other apps.

## 1.0.24 [03-23-2017]

- Update Key.

## 1.0.23 []

- Fixed - UI bugs.
- Added - Audition screen with Machine, Mixer, Master volume and vu meters, machine effects editor.

## 1.0.22 [03-03-2017]

- Fixed FileDialog - Save as not enabling OK for directory selection on init.
- Fixed - Various null pointer UI bugs.

## 1.0.21 [02-27-2017] [Play]

- Released

## 1.0.16-RC8 [02-27-2017]

- Fixed - Compressor sidechain value in Group/Sound import automatically adjusts index offset.
- Fixed - Home > Information screen, removed project information.
- Added - Attribution popup for Template, Group and Sound import. Will show if creator OR vendor are different. If Meta pane open on import, popup is not shown, for obvious reasons. :)
- Fixed - Drag V Scrollbar FileDialog using Setting > Dialog > UI > Show File dialog scroll bar.
- Added - FileDialog Directory Favorites category, left star shows list, right hollow star adds/removes directory.
- Added - Create popup keyboard for machine audition.
- Fixed - If Creator and Vendor are the same, only Creator is used during text display and .caustic export.
- Fixed - Null pointer FileDialog getting Sound/Preset.

## 1.0.15-RC7 [02-24-2017]

- Improved - Loading Template, Group, Sound meta pane remembers visible state.
- Fixed - Audition Sound would play existing notes in pattern A1 and the audition scale.
- Improved - UI for Template, Group, Sound metadata preview unified and more robust.
- Fixed - All Template, Group and Sound information is saved in metadata for quick lookup.
- Improved - Sound/Group meta view title and Sound list layout.
- Improved - Sound export dialog has vendor, url and auto sizes with scroll.
- Fixed - Preset name save in imported library items to exported .caustic file. One exception is the Modular, it is not currently possible.
- Removed - Wake lock setting.

## 1.0.14-RC6 [02-20-2017]

- Fixed - Caustic file metadata view shows full .caustic file information again.
- Fixed - Caustic player - style, skin, arranger entry background.
- Added - Long Press in Template Edit for machine slots, add actions for empty slot, edit/export actions for machine slot.
- Fixed - Better handle Error 2030 EOF for invalid Template files (startup/load Template).
- Fixed - Project preference load corrupt data and crash.
- Fixed - Possible bad config data at startup.
- Fixed - portrait spelling.

## 1.0.13-RC5 [02-15-2017]

- Fixed - Bug with Group/Template saving uids, results in incorrect MachineInput source assignment.

## 1.0.12-RC4 [02-14-2017]

- Fixed - Sound, Group metadata view is not clearing out when selectedFile changes or is null.
- Added - Tag Meta Check when exporting .caustic to library and absolute location.
- Removed - Export as .caustic Screen.
- Added - FileDialog - Long Press list item for Create directory, Rename file and Delete file/directory actions.
- Fixed - FileDialog tap on directory was not registering correctly.

## 1.0.11-RC3 [02-14-2017]

- Updated expire date.

## 1.0.10-RC3 [02-13-2017]

- Fixed - Add wake lock.
- Fixed - +Group is not visible in portrait mode.
- Fixed - Effect insert bypass was not restored.
- Fixed - Delay controls, mode etc.

## 1.0.9-RC2 [02-11-2017]

- Export .caustic from Template edit is not honoring tag metadata.
- Changed - Import group wait time from 2 seconds to 0.5 seconds.
- Added - Import Group - Import Options Dialog.
- Added - Group Export - auto check deps and list deps in list item.

## 1.0.8-RC1 [02-10-2017]

- Fixed - Browser layout with import .caustic and meta data panes, landscape/portrait.
- Fixed - Remove all Callouts and replace with center popup.
- Fixed - Lose not Loose.
- Fixed - Remove double tap from all file operations in browser.
- Fixed - Groups with Modulars now maintain MachineInput relationships.

## 1.0.7-BETA [02-07-2017]

- Added - "Caustic" footer action button in Template edit for quick access to .caustic file export actions.
- Added - Select All/None to import sound dialog.
- Fixed - Import Sound dialog, gives all options for export.
- Changed - Removed the Project menu, for now Guide does not need to Create/Load projects.
- Fixed - BeatBox mute groups were not getting exported.
- Fixed - Group bounds check on Groups to large for insert index + number of group sounds.

## 1.0.6-BETA [02-06-2017]

- Fixed - Piano roll, song automation, pattern automation. Checked on a very complex 14 Sound Group import/ext.

## 1.0.5-BETA [02-05-2017]

- Fixed - Piano Roll import/export.
- Fixed - Song/Pattern automation import/export.
- Fixed - Bug where viewing meta of a Group and going back a directory crashed.

## 1.0.4-BETA [01-29-2017]

- Added - Export Group as. (custom location)
- Added - Allow left drawer dock in Portrait when drawer iconized.
- Fixed - Import Sound/Group - Beatbox has UID for preset name when exported to .caustic
- Fixed - SawSynth not restoring in Sound/Group.
- Moved versioning back to BETA, thought Caustic 3 was going to be released 2 months ago when starting RC.

## 1.0.3-RC3 [01-14-2017]

- Back into new framework, could be bugs.

## 1.0.2-RC2 [11-15-2016]

- Fixed - Key startup.

## 1.0.1-RC2 [11-15-2016]

- Fixed - FileDialog - Portrait view needs detail(when viewing meta pane) on top.
- Added - Home/Information - New, Load project actions to footer.
- Added - Template/Edit - Default template actions with no template loaded to footer.
- Fixed - No active Template - footer item enabled.

## 1.0.0-RC1 [11-04-2016]

- Other - Small tweaks for a stable Release Candidate.
- Fixed - UI improvements and unified action button placements.
- Fixed - Many small bugs with export, machine names.
- Fixed - Export as Sounds default metadata.
- Removed - Library metadata category until further notice.
- Added - AboutDialog Help Documentation url.

## 0.9.28-BETA [10-17-2016]

- Updated expire to 11-01-2016

## 0.9.27-BETA [10-10-2016]

- Fixed - FileDialog - new from .caustic, delay was due to loading full preview rack, disabled temporarily until timing fixed.

## 0.9.26-BETA [90-30-2016]

- Added - SettingsDialog - DoubleTap to reset setting, global reset with Refresh button, top right.
- Fixed - FileDialog - Sort by time was not correct, added icons for sort types.
- Added - AboutDialog - Update check button. Will check for a newer version than what the app is running.
- Fixed - FileDialog - Massive performance increase and memory saving with browsing directories.
- Fixed - FileDialog - null pointer when selecting a parent directory while playing a .caustic file.

## 0.9.25-BETA [90-25-2016]

- Added - FileDialog  - Import .caustic metadata preview improvements, machines used list.
- Added - FileDialog - Preview widget for .caustic songs when creating from .caustic files.
- Fixed - .temp directory in .metadata directory for Project was not getting emptied at app startup.
- Fixed - Type coercion during export as Group, was actually the last Template not disposed correctly.
- Added - Kill app after OK or Cancel selection of a Crash Dialog.

## 0.9.24-BETA [09-23-2016]

- Changed - FILE FORMATS, Uninstall, 0.9.24 or greater is not compatible with earlier files.
- Fixed - Import as sound core track name assignment.

## 0.9.23-BETA [09-14-2016]

- Updated App expiration.

## 0.9.22-BETA [09-14-2016]

- Fixed - Massive performance increase of disk writing operations, save, load, export, import.
- Fixed - Initial install UI starts with navigation open, Template Edit screen.
- Added - Meta preview button to Load Template file browser.

## 0.9.21-BETA [09-13-2016]

- Added - New Setting General > UI > Application screen scale.
- Added - New Setting General > UI > Iconize navigation drawer.
- Removed - Template > Save as action.
- Fixed - Initial directory location of file browser empty.
- Added Template/Scene preview screen. Eventually this will be an edit/export Scene screen.

## 0.9.20-BETA [09-08-2016]

- Fixed - Sometimes export items would not get exported with Groups, Sounds, Presets.
- Added - Meta preview button for +Group import.
- Fixed - Regression in double tap FileBrowser to drill into directory.

## 0.9.19-BETA [08-29-2016]

- Added - Dialog/UI/Show file dialog scrollbar application setting.
- Added - FileDialog - sort by default, name, time (asc/desc).
- Added - FileDialog List/Grid layout toggle button.

## 0.9.18-BETA [08-27-2016]

- Fixed - Remove the ModularDSP directory creation.
- Fixed - Vocoder is not exporting as Sound.
- Fixed - PCMSynth restoring samples out of bounds range error, Rej used to have 60 samples limit, I upped it to 128.
- Fixed - Effect import, Importing a Sound would not set the correct imported values for the Machine's effect inserts.
- Added - Tap logo, Forum Support will open a browser and take you to the apps support forum.

## 0.9.17-BETA [08-26-2016]

- Parity with Caustic Remix 0.7.0.
- FIXED - Import from caustic; file overwrite happens after, creating template
- Caustic Guide officially supports 3.2 beta and also means `.caustic` files saved from now on cannot be opened in 3.1.

## 0.9.16-BETA [08-14-2016]

- App officially in beta state.
- Added - .caustic file metadata pane in New from .caustic file dialog.
- Added - Sound metadata pane in create Sound file dialog.
- Fixed - Export Sound dialog empty background.
- Fixed - Null Reference when adding a Sound to Template.
- Added - Finished graphic icons app wide.
- Fixed - Footer button state validation in export as screens.

## 0.9.15 [08-13-2016]

- Remove all library items and projects, the file format is now frozen. It has been implemented in such a way as to allow future changes and backwards compatibility.
- Base functionality implemented.
- Effects, Master taken out for now.

## 0.9.14 [06-27-2016]

- File format for project and library items stable other than little bugs that may be found.
- !!! **All app folders must be deleted and all library items deleted** as file format changed.
- Changed - Save now saves Project AND Template in one go.
- Added - Group library item type, replaces Modular DSP library item.
- Improved - SDK file format stable.
- Added - Current Template location/size to **Project Information** screen.
- Added - Browser BreadCrumb Library home button. (uses the current configured Library directory)
- Changed - Removed all library item settings paths. Now the root **Library** path is configurable. So when exporting, you can move the **Library** base to a different directory then a child of **CausticGuide**.

## 0.9.13 [06-15-2016]

- !!! **All app folders must be deleted and all library items deleted** as file format changed.
- FIXED Bug import Modular DSP restores machine's default patches.
- UI refactored to export lists, may contain some hidden bugs that need to be fixed.
- UPDATED - SDK to AIR 21 and Feathers 3.0.
- Re-enabled **Effect Chain** import/export.

## 0.9.12 [06-11-2016]

- Changed - **New from caustic** - back to find the file, then name the template.
- FIXED No prompt when saving a caustic file with the same name (overwrite without prompting).
- Added Settings path location to Settings screen title.
- Added `Paths/General` preference **Use Machine type as Sound parent directory**
- Added `Paths/General` preference **Use Machine type as Preset parent directory**
- FIXED Saving multiple files overwrites machines with same name.
- Added **Export as Sounds** overwrite warning, if any Sound exist, a dialog asks to overwrite or cancel. 
- Added **Export as Presets** overwrite warning, if any Presets exist, a dialog asks to overwrite or cancel. 

## 0.9.11 [06-10-2016]

- FIXED Sound audition/importing was restoring default preset. All saved sounds should still have correct values.
- Added Initial support for Modular DSP chains export/import.
- Added `Export/as Modular DSP` navigation item and screen.
- Added `Path/Library` preference **General export directory for Modular DSP quick export**.
- FIXED Machine meta is not correctly checking selected machine with restart.

## 0.9.10 [06-09-2016]

- Added range and null checks for two bugs with loading song files. I cannot reproduce the bugs at this time.
- Added `General/UI` preference **Autocollapse main navigation**.

## 0.9.9 [06-09-2016]

- Took out Import/.cpack as this functionality is not ready to be used.
- Added missing action icons.
- Removed Audition temporarily.
- New empty Template changed screen to Template/Edit.