# Hashing

Catpaq exposes zpaqfranz's full hashing capabilities directly from the Browse tab context menu. You can calculate one or more cryptographic or non-cryptographic hashes of any file without leaving the application.

---

## How to hash a file

1. In the **Browse** tab, select one or more files.
2. Right-click → **Hash** → choose an algorithm.
3. The result is printed in the Log tab.
4. On Windows, if you hashed a **single file**, the result is also automatically **copied to the clipboard**.

---

## Available algorithms

| Algorithm | Flag | Notes |
|-----------|------|-------|
| CRC32 | `-crc32` | Fast 32-bit checksum, not cryptographic |
| XXHash | `-xxhash` | Very fast non-cryptographic hash |
| XXH3 | `-xxh3` | Faster variant of XXHash |
| SHA-1 | `-sha1` | 160-bit, deprecated for security but widely used |
| SHA-256 | `-sha256` | 256-bit, recommended for integrity verification |
| SHA-3 | `-sha3` | NIST standard, Keccak-based |
| BLAKE3 | `-blake3` | Fast modern cryptographic hash |
| MD5 | `-md5` | 128-bit, deprecated for security, still common |
| Whirlpool | `-whirlpool` | 512-bit Miyaguchi–Preneel construction |
| Highway64 | `-highway64` | 64-bit keyed hash by Google |
| Highway128 | `-highway128` | 128-bit variant |
| Highway256 | `-highway256` | 256-bit variant |
| Wyhash | `-wyhash` | Extremely fast non-cryptographic hash |
| Nilsimsa | `-nilsimsa` | Locality-sensitive hash for similarity comparison |
| Entropy | `-entropy` | Shannon entropy of the file (not a hash) |
| Quick | `-quick` | Fast partial hash (first/last blocks only) |
| Zeta | `-zeta` | Custom zpaqfranz hash |
| Franz (multi) | `-franz` | zpaqfranz's composite multi-file hash |
| Franz (single) | `-franz` | Single-file variant of the Franz hash |

---

## Multi-file hashing

When multiple files are selected, all hashes are calculated in a single zpaqfranz call and the results for each file are printed to the Log tab in sequence.

---

## Hash SSD (Multithread)

The **Hash SSD (Multithread)** toggle at the bottom of the Hash submenu enables multi-threaded hashing. When checked, zpaqfranz reads multiple files in parallel, which significantly increases throughput on SSDs and NVMe drives. On spinning disks it may be slower due to seek overhead; leave it unchecked in that case.

This option is only available on Windows.

---

## Clipboard integration (Windows)

On Windows, when you hash a **single file**, the result string is automatically placed on the clipboard. A message box confirms the value. This makes it easy to paste the hash into a document or comparison tool.

For multi-file operations the clipboard is not used; all results appear in the Log tab only.

---

## Practical uses

| Use case | Recommended algorithm |
|----------|-----------------------|
| Quick file integrity check | CRC32, XXHash, or Quick |
| Verifying a download | SHA-256 |
| Comparing two directories for similarity | Nilsimsa |
| Security / compliance | SHA-256 or SHA-3 |
| File identification by content | Franz (single) |
| Measuring compressibility | Entropy |
