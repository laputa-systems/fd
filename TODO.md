Prefix: FDF
Next: 7

# Open work
### FDF-5 · P3 · Provide a reproducible local search performance workload

- **Area:** performance · benchmarks
- **Where:** README.md (§Benchmark); Makefile (no benchmark target); AGENTS.md (Performance workload: none locally)
- **Problem:** README.md links an external benchmark repository, but this tree has no executable benchmark harness or pinned local workload. Search throughput, startup, memory and performance attribution cannot be compared from this checkout.
- **Recommendation:** Design a representative, correctness-checked search workload with pinned fixtures and paired comparison, then add a bounded local entrypoint.
- **Fix with:** bench-pyramid
- **Effort:** M

### FDF-6 · P3 · Terminal version output omits the maintainer footer

- **Area:** Owned-tool CLI
- **Where:** `src/cli/version.rs`; `src/cli/help.rs`; https://github.com/joshuarli/usr/blob/728d4a2b/dotfiles/base/.agents/standards/design-cli.md#owned-tools
- **Problem:** `fd --version` prints its version without the maintainer footer that the owned-tool contract asks for on a terminal.
- **Recommendation:** On a terminal, end the version output with the maintainer footer once. Keep the redirected output as it is, because scripts read it. Test both on a PTY and redirected.
- **Acceptance:** A PTY test and a redirected test cover the version output, and the next release prints it.
- **Fix with:** none
- **Effort:** S

