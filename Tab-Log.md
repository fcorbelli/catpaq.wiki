# Tab Log

The **Log** tab is the system output console. Everything Catpaq does — launching zpaqfranz, parsing its output, validation checks, update downloads — is recorded here in real time.

---

## What is logged

| Event | Example log line |
|-------|-----------------|
| Startup validation | `EXE validation: Computing SHA256...` |
| Archive listing start | `Listing archive: C:\backups\docs.zpaq` |
| Command sent to zpaqfranz | `>>> zpaqfranz.exe e "docs.zpaq" -to "C:\out" -catpaqmode` |
| zpaqfranz stdout lines | raw output from the child process |
| Operation completion | `Exit code: 0` |
| Update check | `Checking for updates...` |
| Error messages | `Hash mismatch: expected ... got ...` |

Lines emitted by zpaqfranz that carry structured telemetry (`@SPK@EXT@`, `@SPK@PRG@`, …) are **filtered out** of the log and used only to drive progress bars. The log stays readable.

---

## Navigation

All output from the currently visible tab is shown. There is no separate log per operation; the log is a single rolling buffer for the session.

A **← Back to Browse** link at the top of the log popup (right-click menu) switches back to the Browse/Add tab when you have been redirected here during an operation.

---

## Right-click menu

| Item | Action |
|------|--------|
| Save system log to file… | Opens a Save dialog; writes the current log content as a plain-text `.txt` file |
| ← Back to Browse | Switches to the Add (Browse) tab |
| Clear log | Clears all lines from the log memo |

---

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Backspace` | Clear the log (same as Clear log in the menu) |

---

## Archive log

There is also a secondary log specific to archive-loading operations (visible below the archive tree in the Archive tab). It records listing progress, version counts, and any warnings encountered while parsing the archive. It has the same right-click menu as the main log.

---

## Debug bridge log

For low-level troubleshooting, Catpaq can write a detailed bridge log to disk. Enable it by adding:

```ini
[Debug]
BridgeLog=1
```

to the INI file. When enabled, every process lifecycle event (process created, stdout line received, process terminated, exit code) is appended to `catpaq_bridge_debug.txt` next to the executable. This file can grow very quickly; disable it when not needed.

See also [Installation → Debug logging](Installation#debug-logging).
