# tidav design notes

These design notes explain why tidav keeps its inline summary report sorted, small and free of runtime dependencies.

Covers inline summary for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Integers are 64-bit, so larger values must be strings, so this case is handled explicitly.
