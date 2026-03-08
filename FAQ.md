# FAQ

## Installation

**Q: Catpaq says "zpaqfranz.exe is missing" on first run.**  
A: `zpaqfranz.exe` (and `zpaqfranz.dll` on Windows) must be in the same folder as `catpaq.exe`. On Windows, Catpaq offers to download them automatically from the GitHub release page. On macOS/Linux you must download `zpaqfranz` manually from [https://github.com/fcorbelli/zpaqfranz](https://github.com/fcorbelli/zpaqfranz) and place it next to `catpaq`.

**Q: The Open button is greyed out and the log says "hash validation failed".**  
A: The SHA-256 hash of `zpaqfranz.exe` or `zpaqfranz.dll` does not match what Catpaq expects. This usually means you have a different (possibly newer or older) version of zpaqfranz than the one Catpaq was built against. Download the correct matching version, or use the Internet Update button to fetch the exact expected version.

**Q: On macOS/Linux, Catpaq starts but "Open" does nothing.**  
A: Make sure `zpaqfranz` is executable (`chmod +x zpaqfranz`) and located in the same folder as the `catpaq` binary.

---

## Archives

**Q: I opened an archive but the file list is empty.**  
A: This can happen if the archive uses a password and the wrong password (or no password) was entered. Close and reopen the archive, entering the correct password when prompted.

**Q: The archive loads but some files appear in red with strikethrough.**  
A: Those files were present in an earlier version of the archive but were later deleted (marked as removed in a subsequent backup). They are not recoverable from the current archive state, but they are visible in the history. Use the Time Machine to navigate to a version where the file still existed, then extract it from there.

**Q: The Time Machine trackbar only has one position.**  
A: The archive has only one version (a single backup snapshot). The trackbar only shows multiple positions when the archive contains two or more versions.

**Q: Filtering by filename shows no results even though I can see the file.**  
A: The filter matches against the full path stored in the archive, not just the file name. Try a shorter, more general search term. The filter is case-insensitive.

---

## Extraction

**Q: Extraction completes but the destination folder is empty.**  
A: Check the log tab for error messages from zpaqfranz. Common causes: wrong password, insufficient disk space, or a path rewrite (`-to` / `-find` / `-replace`) that redirected files to an unexpected location.

**Q: The progress bar does not move during extraction.**  
A: This requires zpaqfranz version 64.7a or later, built with the `-catpaqmode` telemetry patch. Older versions do not emit structured progress lines and the bar will remain at zero until completion.

**Q: The extraction dialog shows "Bridge is busy, please wait".**  
A: Another operation (listing, hashing, or a previous extraction) is still in progress. Wait for it to complete or abort it before starting a new extraction.

---

## Hashing

**Q: The hash result does not appear in the log.**  
A: For single-file hashing on Windows, the result is copied to the clipboard automatically and a message box shows it. For multi-file hashing, all results are printed to the Log tab.

**Q: Hash SSD (Multithread) is greyed out.**  
A: This option is only available on Windows and requires a build of zpaqfranz that supports the multithread hash flag.

---

## Interface

**Q: The interface looks very small / very large on my screen.**  
A: Adjust the zoom slider in the Settings tab (50%–250% in steps of 10%). The setting is saved and restored on next launch.

**Q: I accidentally hid a folder/tree in the Archive tab and cannot get it back.**  
A: Right-click anywhere in the tree and choose **Show all**. This restores all hidden items. Note that hidden items are only hidden in the current session; they reappear automatically when you reopen the archive.

**Q: The language I selected shows some strings in English.**  
A: The language file for that language is incomplete. Missing keys fall back to the built-in English string. You can contribute translations by editing the `languages_<name>.ini` file in the application folder.

---

## Debug

**Q: I want to see what commands Catpaq is sending to zpaqfranz.**  
A: Every command is printed in the log window (and the Log tab) immediately before execution. You can also enable bridge debug logging by adding `BridgeLog=1` under `[Debug]` in the INI file; this writes detailed process lifecycle information to `catpaq_bridge_debug.txt`.
