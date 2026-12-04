# cebob design notes

These design notes explain why cebob keeps its aaaa pair report sorted, small and free of runtime dependencies.

Covers aaaa pair for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, so this case is handled explicitly.
