# Extract and Test

The **Extract** and **Test** dialogs share the same window (`frmExtract`). They are opened from the Archive tab context menu, from the Add tab, or programmatically.

---

## Extract dialog

### Fields

| Field | Description |
|-------|-------------|
| Info line | Shows what is being extracted: archive name, file/folder, version |
| Destination folder | Where extracted files will be written. Type a path or click `...` to browse. The last 10 used paths are remembered in the drop-down. |
| To | Optional: override the destination sub-path inside the archive (`-to`) |
| Find | Optional: rename files during extraction — search string (`-find`) |
| Replace | Optional: rename files during extraction — replacement string (`-replace`) |

### How it works

1. Enter a destination folder (required).
2. If the folder already exists, Catpaq will ask whether to overwrite existing files.
3. If the folder does not exist, it is created automatically.
4. Click **Extract** to start.

The command sent to zpaqfranz is shown in the log window before execution, so you can always see exactly what was run.

### Path rewriting

The **To / Find / Replace** fields map to zpaqfranz's `-to`, `-find` and `-replace` options. They allow extracting files to a different path or renaming them on the fly. Leave them empty for a standard extraction.

---

## Test dialog

The **Test** mode runs `zpaqfranz t` on the archive, which verifies the integrity of every block without writing any files to disk. Optionally, you can specify a temporary folder where zpaqfranz will decompress data during the test (useful if your system's temp space is limited).

---

## Progress bar and ETA

While an operation is running:

- The **progress bar** shows the percentage of data processed (0–100%).
- The **ETA label** shows the estimated time remaining in `HH:MM:SS` format. Hours are capped at `99`.
- The **ABORT button** (red, bold) appears. Clicking it asks for confirmation before sending a termination signal to the zpaqfranz process.

All three controls are hidden when no operation is in progress.

Progress data comes from the `@SPK@EXT@` telemetry protocol emitted by zpaqfranz when launched with `-catpaqmode`. Updates arrive approximately once per second.

---

## After extraction

When an extraction completes successfully, Catpaq shows a confirmation dialog and asks:

> **Open destination folder?**  (default: **No**)

Clicking **Yes** opens the destination folder in the system file manager (Explorer on Windows, Finder on macOS, default file manager on Linux).

---

## Aborting

Clicking **ABORT** during an operation:

1. Asks for confirmation ("Abort current operation?").
2. On confirmation, sends a termination signal to the zpaqfranz process.
3. Logs `>>> Abort requested by user...`.
4. The operation summary line will read `--- Extraction ABORTED by user ---`.

Closing the window while an operation is running also triggers the abort confirmation.

---

## Log

All output from zpaqfranz is shown in the log area (lower portion of the dialog). You can:

- Right-click → **Save log to file** to export the log as a `.txt` file.
- Right-click → **Clear log** to clear the log area.

Progress percentage lines (e.g. `9.51% 00:00:28 ...`) are filtered out of the log and used only to drive the progress bar, so the log stays clean.
