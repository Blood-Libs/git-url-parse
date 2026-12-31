# NOTICE

`git_url_parse` (`Blood-Libs/git-url-parse`) is an independent, clean-room pure
Blood implementation of a Git repository URL parser, normalizer, and hosting
provider metadata extractor.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `tjtelan/git-url-parse-rs` (`git-url-parse` `0.6.0`)
  - **Repository:** <https://github.com/tjtelan/git-url-parse-rs>
  - **Crates.io `git-url-parse 0.6.0` VCS SHA (`.cargo_vcs_info.json`):** `b3e5069c91b2e97d4842adf1771bc628f99d1fd2`
  - **Original Author / Copyright:** T.J. Telan (`<t.telan@gmail.com>`) and `git-url-parse-rs` contributors
  - **Original License:** MIT License (`MIT`)
- **Specifications Studied:**
  - RFC 3986 (Uniform Resource Identifier Generic Syntax — adapted for Git transport and SCP-like URLs)
  - WHATWG URL Standard (final validation semantics corresponding to `url 2.5`)

## Semantics Implemented

- **Single-Pass LUT Byte Scanner (`lut.blood`, `parser.blood`):** O(1) 256-byte
  classification lookup table (`URI_LUT`) and UTF-8 scalar decoder matching
  `git-url-parse 0.6.0`'s RFC 3986 adaptation across `https://`, `http://`,
  `ssh://`, `git+ssh://`, `ssh+git://`, `git://`, short `git:`, `ftp://`,
  `ftps://`, `file://`, SCP-like `git@host:owner/repo.git` / `host:owner/repo.git`,
  and local Unix/Windows paths, with NUL-byte rejection and RFC 3986 / WHATWG
  URL validation.
- **Zero-Allocation Borrowed & Owned APIs (`types.blood`, `parser.blood`):**
  Stack-only `GitUrlRef` (`parse_bytes` / `parse_ref`, verified at `0` heap
  allocations via `@budget(max_heap_allocs: 0)`), owned `GitUrl` (`parse`,
  `parse_to_url` / `normalize_url`, `trim_auth`, `to_str`, `to_url_str`),
  `GitUrlParseHint`, `GitUrlParseError` (all 10 variants), and `Scheme`.
- **Hosting Provider Extractors (`provider.blood`):** `GitProvider` trait
  (`GitUrl.provider_info<P>`), `GenericProvider` / `GenericProviderRef`
  (GitHub, Bitbucket, Codeberg, Gitea, self-hosted `owner/repo`),
  `GitLabProvider` / `GitLabProviderRef` (arbitrarily nested subgroups with
  zero-alloc indexing), `AzureDevOpsProvider` / `AzureDevOpsProviderRef`
  (HTTPS `_git` and SSH `v3` forms), and host-based `ProviderKind` detection.

This repository contains no source code copied verbatim from any upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
