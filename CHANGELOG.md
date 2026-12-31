# Changelog

All notable changes to `git_url_parse` (`Blood-Libs/git-url-parse`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Lookup Table & UTF-8 Scanner (`lut.blood`):** Single 256-byte bitmask table
  (`URI_LUT`) classifying RFC 3986 scheme, alphanumeric, unreserved, reg-name,
  pchar, path, and non-ASCII bytes in O(1), with safe non-trapping UTF-8 scalar
  decoding and zero-allocation ASCII case-folding and suffix helpers.
- **Core Borrowed & Owned Types (`types.blood`):** `Span`, `SchemeKind`,
  `Scheme`, `GitUrlParseHint`, all 10 `GitUrlParseError` variants with stable
  `code()` and `to_str()`, stack-only zero-allocation `GitUrlRef`, and owned
  `GitUrl` with `trim_auth`, `to_str` (`Display`), `to_url_str`
  (`url_compat_display`), `has_git_suffix`, and `scheme_class`.
- **Single-Pass Git URL Parser & Validator (`parser.blood`):** `parse_bytes`,
  `parse_ref`, `GitUrl.parse` / `parse`, `GitUrl.parse_to_url` / `normalize_url`,
  and `trim_auth` matching `git-url-parse 0.6.0` semantics across HTTPS, HTTP,
  SSH, `git+ssh://`, `ssh+git://`, `git://`, short `git:`, FTP/FTPS, `file://`,
  SCP-like SSH, custom ports, auth credentials, local Unix/Windows paths, NUL
  byte rejection, and RFC 3986 / WHATWG URL validation.
- **Hosting Provider Extractors (`provider.blood`):** `GitProvider` trait with
  `GitUrl.provider_info<P>()`, `GenericProvider` / `GenericProviderRef`
  (GitHub/Bitbucket/Codeberg/Gitea/self-hosted), `GitLabProvider` /
  `GitLabProviderRef` (arbitrarily nested subgroups with zero-alloc
  `subgroup_at`), `AzureDevOpsProvider` / `AzureDevOpsProviderRef` (HTTPS `_git`
  and SSH `v3`), and host-based `ProviderKind` (`detect_provider` /
  `detect_provider_ref`).
- **Verification Suite:** 38 VM tests across `git_url_parse_tests.blood`
  (porting all upstream `parse.rs`, `provider.rs`, `trim_auth.rs`,
  `url_interop.rs`, and `examples/` vectors plus edge-case regressions) and
  `budget_property_tests.blood` (`@budget(max_heap_allocs: 0)` proofs,
  borrowed-vs-owned `std.Tape` equivalence properties, `trim_auth`/normalization
  invariants, and arbitrary-byte zero-trap fuzzing).
