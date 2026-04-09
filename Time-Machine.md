# Time Machine

The **Time Machine** is the version navigation system built into the Archive tab. Because ZPAQ is a *journaling* format, every time you add files to an archive a new numbered version is created. The Time Machine lets you travel back to any of those versions and inspect or extract files exactly as they were at that point in time.

---

## The trackbar

The horizontal trackbar at the bottom of the Archive tab is the Time Machine control.

| Position | Mode | What is shown |
|----------|------|---------------|
| 0 (leftmost) | **All Versions** | Every file that has ever appeared in the archive, across all versions. Sub-rows show the full history of each file. |
| 1 | Version 1 | The archive as it was after the first backup |
| 2 | Version 2 | The archive as it was after the second backup |
| … | … | … |
| N | Latest version | The current state of the archive |

Moving the slider updates the tree instantly; no reload is needed.

---

## Version button

Above the trackbar there is a button that shows the **current version number** and its **date/time stamp** (e.g. `v12  2024-11-03 14:22:05`). Clicking the button jumps back to position 0 (All Versions mode).

---

## All Versions mode (position 0)

In this mode the tree shows every file that has ever existed in the archive:

- **Active files** — shown normally; the version number shown is the last version in which the file appeared.
- **Deleted files** — shown in **red with strikethrough**. They were present in an earlier version but were later removed (a delete marker was added in a subsequent backup run).

Each file row can be expanded (click the `▶` arrow) to reveal a sub-row for every version that file has. Each sub-row shows: version number, date, time, size.

This is the mode to use when you need to find when a file changed or when a file was deleted.

---

## Single-version mode (positions 1–N)

When the slider is at any position other than 0, the tree shows the **archive state at that exact version**:

- Files that had not been added yet (version > current position) are hidden.
- Files that had been deleted by that version are hidden.
- The version column shows the version number in which each file last appeared **up to** the selected position.

This is the mode to use when you want to restore a complete point-in-time snapshot.

---

## Extracting from a specific version

1. Move the trackbar to the desired version.
2. Right-click the file or folder you want to recover.
3. Choose **Extract file (GUI)** or **Extract folder (GUI)**.

Catpaq automatically appends `-until <version>` to the zpaqfranz command, ensuring that zpaqfranz uses exactly the data from that version — not the latest.

---

## How versions are created

A new version is created every time you run `zpaqfranz add` (or use the Add function in Catpaq's Browse tab). Each version is independent and append-only: existing data is never overwritten. This means:

- You can always go back to any previous state.
- Deleted files are not truly deleted from the archive; they are only hidden after the delete marker version.
- Archives can grow large if you add many versions without pruning.

---

## Single-version archives

If the archive was created with a single `add` operation and never updated, the trackbar will have only **two positions** (0 = All Versions, 1 = Version 1). Both views will look identical because there is only one version.

---

## Tips

- Use **All Versions** mode to investigate the full history before deciding which version to extract from.
- Use **Single Version** mode to get a clean, current view of the archive.
- The filter box works in both modes and is applied before the version filter.
- Hidden folders/trees (right-click → Hide) are independent of the Time Machine — they affect display only and are not related to version state.
