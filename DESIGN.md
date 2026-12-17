# zukov design notes

These design notes explain why zukov keeps its compat fix report sorted, small and free of runtime dependencies.

Covers compat fix for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
