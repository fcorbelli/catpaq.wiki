# Encryption

Catpaq supports two independent encryption layers, both implemented by zpaqfranz. You can use either one alone or combine them for double-layer protection.

---

## AES encryption (`-key`)

Standard AES-256 encryption applied to the ZPAQ archive data.

- **Password flag:** `-key <password>`
- All file data and filenames are encrypted.
- The same password must be provided every time the archive is opened.
- If you lose the password, the archive cannot be recovered.

When Catpaq opens a password-protected archive, it automatically detects the encryption and prompts for the password before listing the contents.

---

## Franzen encryption (`-franzen`)

An additional encryption layer specific to zpaqfranz, applied on top of (or instead of) AES.

- **Password flag:** `-franzen <password>`
- Archives using this layer have the `.zpaq.franzen` extension by convention.
- Can be combined with AES encryption.

---

## Combined encryption

Both layers can be active at the same time:

```
zpaqfranz add archive.zpaq files -key aespassword -franzen franzenpassword
```

When Catpaq opens such an archive, it prompts for both passwords in sequence: first AES, then Franzen.

---

## Entering passwords in Catpaq

### Interactive prompt

When you open an encrypted archive via the **Open** button or by double-clicking in the Browse tab, Catpaq detects the encryption and shows a password dialog. Enter the password(s) and click OK.

### Command-line pre-supply

You can pass passwords on the command line to skip the interactive prompt:

```
catpaq "archive.zpaq" -key mypassword
catpaq "archive.zpaq.franzen" -franzen mypassword
catpaq "archive.zpaq" -key aespass -franzen franzenpass
```

> **Warning:** Passwords passed on the command line are visible in process listings and shell history. Use with caution on shared or multi-user systems.

See also [Command Line](Command-Line).

---

## Password storage

Catpaq does **not** store passwords in the INI file or anywhere on disk. Every time you open an encrypted archive you must provide the password.

If you open an archive via file association (double-click in Explorer) and the archive is encrypted, Catpaq will show the password prompt immediately after launch.

---

## Detecting encryption

Catpaq relies on zpaqfranz to detect whether an archive is encrypted. If you attempt to open an encrypted archive without providing a password, the listing will either be empty or show an error in the Log tab. Close the archive with the **Open** button and reopen it, supplying the correct password when prompted.

---

## Best practices

- Use a strong, unique password for each archive.
- Store the password in a password manager, not in a text file next to the archive.
- If the archive is very sensitive, use both `-key` and `-franzen` together.
- Test that you can decrypt the archive successfully before relying on it for backup.
