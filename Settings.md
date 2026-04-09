# Settings

The **Settings** tab groups all persistent preferences. Changes are saved automatically to the INI file.

---

## File associations (Windows only)

| Button | Action |
|--------|--------|
| Associate .zpaq / .zpaq.franzen | Registers Catpaq as the default handler for those extensions in the Windows registry. A double-click on any `.zpaq` file will open it directly in Catpaq. **Requires Administrator rights.** |
| Disassociate | Removes the registry entries. **Requires Administrator rights.** |

The admin status label below the buttons shows whether Catpaq is currently running with elevated privileges. File association changes require elevation; if not running as admin, the buttons will show a message asking you to restart as administrator.

---

## Font

The **tree font** controls how text is rendered in the file list (Tab Add) and the archive tree (Tab Archive).

Click **Change tree font** to open the font picker. The selected font name and size are shown below the button and saved to the INI file.

You can also change the font size interactively using **Ctrl+MouseWheel** while the focus is on the tree.

---

## Zoom

The **zoom slider** scales the entire interface from 50% to 250% in steps of 10%.

- The current zoom percentage is shown next to the slider.
- Zoom affects font sizes, row heights, panel sizes and button heights throughout the application.
- The default zoom is 100%.

---

## Language

The **language selector** lists all language files found in the application folder. Language files follow the naming convention `languages_<name>.ini` and contain a `[Strings]` section with key=value translations.

Selecting a language applies it immediately and saves the choice. Selecting *English* (the default) removes any active translation.

To add a new language, create a file named `languages_<yourname>.ini` in the same folder as `catpaq` and add your translations under `[Strings]`. See the existing language files for the list of available keys.

---

## Save history of recent paths

The **Save history of recent paths** checkbox controls whether Catpaq remembers the folders and archives you have visited recently.

When enabled (default):
- The **path bar** in the Browse tab is a drop-down. The last 10 visited folders appear in the list for quick navigation. Selecting a past folder from the drop-down navigates to it immediately.
- The **Extract dialog** remembers the last 10 destination folders used for extraction.
- The **Archive dialog** remembers the last 10 archives opened.

When disabled, no history is saved and the drop-downs show only the current value. Unchecking the checkbox immediately erases all stored history from the INI file.

History is stored in the INI file under the sections `[RecentAddPaths]`, `[RecentExtractPaths]` and `[RecentArchives]`.

---

## Check for updates at startup

The **Check for updates at startup** checkbox (below the Internet Update button) controls whether Catpaq automatically checks for a newer version when it starts. When enabled, the check runs silently in the background; a notification is shown only if a new version is found.

---

## Internet Update (Windows only)

The **Check for update** button connects to the official GitHub release page and compares the current build number with the latest available version.

- If a newer version of `zpaqfranz.exe` / `zpaqfranz.dll` is available, it is downloaded and verified (SHA-256) before replacing the existing files.
- If a newer build of `catpaq.exe` itself is available, it is also downloaded and applied.
- The update process is logged in the Log tab in real time.

No update is applied without user confirmation, and no file is written until its hash is verified.

---

## Browse build folder

Opens the folder containing `catpaq.exe` in the system file manager. Useful for quickly accessing the INI file, log files or the language files.

---

## Window geometry

The position, size and column widths of the main window are saved automatically every 2 seconds (if they have changed) and restored on the next launch. If no INI file exists, the window is centered and sized at 80% of the working area.
