# Adding Files to an Archive

Catpaq lets you add files and folders to a ZPAQ archive directly from the Browse tab. Every add operation creates a new *version* (snapshot) in the archive; existing data is never overwritten.

---

## Step-by-step

1. Open the **Browse** tab (Tab Add).
2. Navigate to the folder containing the files you want to archive.
3. Select one or more files or folders in the list.
4. Right-click and choose one of:
   - **Add selected files to ZPAQ…** — adds only the selected items.
   - **Add all to ZPAQ** — adds everything currently visible in the folder (respecting any active filter).
5. In the dialog that opens, choose a destination archive (existing or new).
6. Set any options (password, compression level, etc.).
7. Click **Add**. Progress is shown in the Log tab.

---

## Selecting files

- Click a single row to select it.
- Hold `Ctrl` and click to add/remove individual items from the selection.
- Hold `Shift` and click to select a range.
- Press `Ctrl+A` to select all files in the current folder.

Folders can be selected together with files; zpaqfranz will recursively add everything inside them.

---

## Destination archive

When the add dialog opens you can:

- **Type a path** to an existing `.zpaq` file — the files will be added as a new version.
- **Type a new path** — zpaqfranz will create the archive from scratch.
- **Browse with `…`** — opens a file picker to select or create an archive.

The last 10 used archive paths are remembered in the drop-down for quick reuse.

---

## Compression options

The command sent to zpaqfranz uses the `add` verb. Common options you can set in the dialog:

| Option | zpaqfranz flag | Notes |
|--------|---------------|-------|
| AES password | `-key <password>` | Encrypts all added data with AES-256 |
| Franzen password | `-franzen <password>` | Additional Franzen-layer encryption |
| Compression method | `-method <n>` | 0 = store, 1–5 = increasing compression |
| Thread count | `-threads <n>` | Default: number of CPU cores |

---

## What happens during add

1. Catpaq builds the zpaqfranz command and prints it in the Log tab (`>>>` prefix).
2. `zpaqfranz add` is launched as a child process.
3. Progress is reported in real time via the `@SPK@PRG@` telemetry protocol:
   - The progress bar fills as data is processed.
   - The ETA label counts down.
4. When zpaqfranz exits, Catpaq logs the exit code.
   - Exit code `0` = success.
   - Any other exit code = error; check the Log tab for details.

---

## Versioning

Every successful add operation increments the archive version counter by 1. You can inspect all versions in the Archive tab using the [Time Machine](Time-Machine).

There is no automatic deduplication between add operations at the Catpaq level — that is handled entirely by zpaqfranz's block-level deduplication.

---

## Archive Browse Mode and adding

If you are currently in **Archive Browse Mode** (the file list shows the contents of a `.zpaq` file), the Add and Extract buttons operate on the archive you are browsing, not the current filesystem folder. Return to the filesystem by double-clicking the `..` row or pressing `Backspace`.
