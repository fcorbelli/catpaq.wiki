# Command Line

Catpaq accepts a small number of command-line arguments for integration with shell scripts, file managers and OS-level file associations.

---

## Syntax

```
catpaq [archive] [-key <password>] [-franzen <password>]
```

All arguments are optional. If no archive is specified, Catpaq opens normally on the Add tab.

---

## Arguments

### `archive`

Path to a `.zpaq` or `.zpaq.franzen` file to open at startup.

```
catpaq "D:\Backups\myfiles.zpaq"
```

Catpaq will load the archive immediately after startup and switch to the Archive tab. This is also the mechanism used by file associations: when you double-click a `.zpaq` file in Explorer, Windows passes the path as the first argument.

### `-key <password>`

AES decryption password. If the archive is AES-encrypted and this argument is provided, Catpaq will use it automatically without prompting.

```
catpaq "D:\secret.zpaq" -key mysecretpassword
```

> ⚠️ Passing passwords on the command line may expose them in process listings. Use with caution on shared systems.

### `-franzen <password>`

Franzen-layer decryption password. Same behaviour as `-key` but for the Franzen encryption layer.

```
catpaq "D:\secret.zpaq.franzen" -franzen mypassword
```

Both `-key` and `-franzen` can be combined when the archive uses both encryption layers:

```
catpaq "D:\secret.zpaq" -key aespass -franzen franzenpass
```

---

## File association

On Windows, registering the file association (Settings tab → **Associate .zpaq / .zpaq.franzen**) adds the following registry entries:

```
HKEY_CLASSES_ROOT\.zpaq           → CatpaqArchive
HKEY_CLASSES_ROOT\.franzen        → CatpaqArchive
HKEY_CLASSES_ROOT\CatpaqArchive\shell\open\command
    → "C:\path\to\catpaq.exe" "%1"
```

After registration, double-clicking any `.zpaq` file in Explorer opens it directly in Catpaq.

---

## Examples

Open an archive:
```
catpaq "C:\backups\documents.zpaq"
```

Open an AES-encrypted archive with the password pre-supplied:
```
catpaq "C:\backups\secret.zpaq" -key hunter2
```

Open with both passwords:
```
catpaq "C:\backups\double.zpaq" -key aeskey -franzen franzenkey
```
