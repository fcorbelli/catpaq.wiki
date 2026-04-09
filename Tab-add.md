# Tab Add

The **Add** tab is a built-in file browser. It lets you navigate your filesystem and interact with ZPAQ archives directly — adding files, extracting, testing, and calculating hashes — without leaving Catpaq.

---

## Navigation

The top bar contains:

- **Drive selector** (Windows): drop-down to switch between drives.
- **Path bar** (drop-down): shows the current folder. You can type a path directly and press `Enter` to navigate to it. The drop-down lists the last 10 folders you have visited; selecting one navigates there immediately. History is saved to the INI file and can be disabled in [Settings](Settings#save-history-of-recent-paths).
- **Up button (`..`)**: navigate to the parent folder (`Backspace` also works).
- **Refresh button**: reload the current folder (`F5` also works).
- **Filter box**: type and press `Enter` to filter by file name substring.

Double-clicking a folder navigates into it. Double-clicking a `.zpaq` or `.zpaq.franzen` file opens it in **Archive Browse Mode** (see below).

---

## File list columns

| Column | Content |
|--------|---------|
| Name | File or folder name (folders end with `/`) |
| Size | File size (formatted) |
| Modified | Last modification date/time |
| Created | Creation date/time |
| Attr | File attributes (R=ReadOnly, H=Hidden, S=System, A=Archive) |
| Ext | File extension |

Clicking a column header sorts the list. Folders always appear before files regardless of the sort column.

---

## Right-click menu

### On files and folders

| Item | Action |
|------|--------|
| Add selected to ZPAQ | Add selected items to a ZPAQ archive |
| Add all to ZPAQ | Add everything in the current folder |
| Extract to folder | Extract selected items from a ZPAQ (if a ZPAQ is selected) |
| Test ZPAQ | Run integrity test on the selected archive |
| Open | Open the selected file with its default application |
| Open in Explorer | Open the containing folder in the system file manager |
| Rename | Rename the selected file |
| Delete | Delete the selected file (with confirmation) |
| Create folder | Create a new subfolder |
| Properties | Show file properties |

### Hashing

The **Hash** submenu calculates cryptographic or non-cryptographic hashes of selected files. Available algorithms:

CRC32, XXHash, SHA-1, SHA-256, SHA-3, XXH3, BLAKE3, MD5, Whirlpool, Highway64/128/256, Wyhash, Nilsimsa, Entropy, Quick, Zeta, Franz (multi-file and single-file).

On Windows, when a single file is hashed, the result is automatically copied to the clipboard.

The **Hash SSD (Multithread)** option (bottom of the hash submenu) enables multi-threaded hashing for faster results on SSDs.

---

## Archive Browse Mode

When you double-click a `.zpaq` file in the file list, Catpaq switches to **Archive Browse Mode**:

- The file list background turns light grey to indicate you are inside an archive.
- The path box shows `[ARCHIVE] path/to/file.zpaq`.
- The list shows the files contained in the archive (latest version only).
- The popup menu changes to archive-specific actions: extract selected file, extract all, go back.
- Double-clicking `..` (the first row) exits archive browse mode and returns to the filesystem.

This mode is intended for quick inspection of simple (single-version) archives. For multi-version archives, use the [Archive tab](Tab-Archive).

---

## Adding files to an archive

Select one or more files/folders, then choose **Add selected to ZPAQ** or **Add all to ZPAQ** from the right-click menu. A dialog will ask you for the destination archive path and any options (passwords, compression level, etc.).

The add operation runs in the background; progress is shown in the Log tab.
