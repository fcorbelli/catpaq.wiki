# Tab Archive

The **Archive** tab is the main view for inspecting the contents of a ZPAQ archive. You reach it after opening a file with the **Open** button or by double-clicking a `.zpaq` file in the file browser (Tab Add).

---

## Opening an archive

Click **Open** and select a `.zpaq` or `.zpaq.franzen` file.

If the archive is encrypted, a password dialog will appear:
- AES encryption → prompts for `-key` password
- Franzen encryption → prompts for `-franzen` password  
- Both → prompts for both in sequence

The archive listing is loaded in the background. A progress bar at the bottom shows loading progress. On Windows this uses the DLL directly and is very fast; on other platforms it uses the `zpaqfranz` executable.

---

## The file tree

Once loaded, all files and folders inside the archive are shown in a virtual tree with the following columns:

| Column | Content |
|--------|---------|
| Name | File or folder path (folders shown in **green bold**) |
| Ver | Version number in which this file last appeared |
| Date | Date of that version |
| Time | Time of that version |
| Size | Compressed or uncompressed size |

**Folders** are identified by a trailing `/` in the path and are rendered in green bold.

**Deleted files** (files removed in a later version) are shown in red with strikethrough.

Clicking a column header sorts the list by that column. Clicking again reverses the sort direction.

### Expanding versions

In **All Versions** mode (see Time Machine below), each file row can be expanded to show all historical versions of that file — one sub-row per version, showing version number, date, time and size. Deleted versions appear in red strikethrough.

---

## Filtering

The filter box at the top of the tab performs a case-insensitive substring search on file names. Press **Enter** to apply. Clear the box and press Enter to remove the filter.

---

## Time Machine

The **trackbar** at the bottom of the Archive tab is the Time Machine. It lets you navigate through the version history of the archive.

- **Position 0** (leftmost): *All Versions* mode — shows all files across all versions with their complete history.
- **Position 1 to N**: *Single Version* mode — shows the state of the archive as it was at that specific backup version. Files that did not exist yet or had been deleted by that point are hidden.

The button above the trackbar shows the current version number and its date/time stamp. Click it to jump back to position 0.

---

## Extracting files

Right-click a file or folder in the tree to open the context menu:

| Menu item | Action |
|-----------|--------|
| Extract file (GUI) | Opens the [Extract dialog](Extract-and-Test) for the selected file |
| Extract file (text) | Asks for a destination path via a text input box |
| Extract folder (GUI) | Opens the Extract dialog for the selected folder |
| Extract folder (text) | Asks for a destination path via a text input box |
| Extract all (latest) | Opens the Extract dialog to extract the entire archive |
| Copy file name | Copies the file name to the clipboard |
| Copy full path | Copies the full path inside the archive to the clipboard |

When extracting a file in *Single Version* mode, the exact version shown in the tree is extracted (using `-until <version>`).

---

## Hiding entries

You can declutter the tree without modifying the archive:

| Action | Keyboard | Effect |
|--------|----------|--------|
| Hide folder | `Delete` | Hides this exact folder path from the tree |
| Hide tree | `Ctrl+Delete` | Hides this folder and all its children |
| Show all | (context menu) | Restores all hidden items |

Hidden items are stored in memory only; they reappear when you reload the archive.
