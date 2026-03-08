# Overview

## What is Catpaq?

Catpaq is a graphical user interface for **zpaqfranz**, a command-line archiver that uses the ZPAQ format. ZPAQ is a journaling format: every time you add files to an archive a new *version* (snapshot) is created, and older versions are never overwritten. This gives you a built-in history of every backup you have ever made.

Catpaq handles the interaction with zpaqfranz for you — you never have to type a command line for day-to-day operations.

---

## What Catpaq is NOT

Catpaq does **not** compress or decompress files by itself. It is purely a front-end. The actual work is always done by `zpaqfranz` (an external executable that must be present in the same folder as `catpaq`, +`zpaqfranz.dll` on Win64 ).

---

## Supported archive types

| Extension | Description |
|-----------|-------------|
| `.zpaq` | Standard ZPAQ archive, optionally AES-encrypted (`-key`) |
| `.zpaq.franzen` | ZPAQ archive with Franzen-layer encryption (`-franzen`) |

Both single-version and multi-version (journaled) archives are supported.

---

## Architecture

```
catpaq.exe  ←→  zpaqfranz.exe   (process, pipe)
               zpaqfranz.dll    (Windows only — fast listing via DLL call)
```

On **Windows**, the archive listing (`pakka … -catpaqmode -all`) is performed by calling the DLL directly in-process for maximum speed. All other operations (extract, test, add, hash) always spawn `zpaqfranz.exe` as a child process and read its stdout through a pipe.

On **macOS** and **Linux**, the DLL is not used; all operations go through the `zpaqfranz` executable (as today).

---

## Telemetry protocol

When Catpaq launches zpaqfranz it appends `-catpaqmode` to the command line. In this mode zpaqfranz emits structured progress lines on stdout:

| Tag | Used for |
|-----|----------|
| `@SPK@PRG@perc@lavorati@totali@eta` | Add / pakka listing progress |
| `@SPK@EXT@perc@lavorati@totali@eta@percfile` | Extract / test progress |
| `@SPK@DEC@perc@lavorati@totali@eta` | Decompression phase |

These lines are intercepted by the bridge (`uzpaqbridge`) in a dedicated reader thread and converted into real-time progress bar updates in the GUI without ever appearing in the log window.

---

## Security

On Windows, Catpaq verifies the SHA-256 hash of both `zpaqfranz.exe` and `zpaqfranz.dll` against expected values embedded at compile time. If the hashes do not match, the Open button is disabled and an error is shown. This prevents tampered or mismatched binaries from being used silently.
