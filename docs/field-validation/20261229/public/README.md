# NTFS Deduplication 0x0103 — Field Validation

Experiment date: 2026-12-29 | Complete

| Metric | Before | Remaining | Migrated (size confirmed) |
|---|---:|---:|---:|
| Files | 112 | 14 | 98 |
| Bytes | 114352419254 | 13890856 | 114338528398 |
| GiB | 106.499 | 0.013 | 106.486 |

Migration coverage: 87.500% of files; 99.988% of bytes.

## Baseline error statistics

- evidence: previous conversation log analysis (not reprocessed locally)
- unique read error files: 112
- unique verification failed: 112
- enodata files: 87
- eio files: 25
- read error events: 238

## Independent checksum comparisons

- Baseline ISO copies: 25 (69.687 GiB).
- Matches: 17 (51.300 GiB), including 4 publisher-reference matches.
- Mismatch: 0; missing: 0; read error: 0; size mismatch: 0; no reference: 8.
- Duplicate copies are counted separately. Unidentified ISO names are not published.
- Third-party catalogue/forum references are not publisher-signed evidence.
- A checksum mismatch is not by itself proof of a recovery defect (the reference may describe a different build).
- Migration is inferred from absence at source plus matching size at destination, not a content check of every file.
- Checksum results concern the destination after migration. Cached results reuse a complete digest only when file identity, size and timestamps agree.
- No raw filesystem paths or rsync logs are included.

See iso-validation.tsv for results and source URLs; publisher means published by the project, not that a signature was independently verified.
