# `git_url_parse` — Pure Blood Zero-Alloc Git URL Parser & Provider Extractor

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/git-url-parse/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/git-url-parse/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/git-url-parse@v0.1.0 --name git_url_parse`
> **Docs & Benchmarks:** [blood-libs.github.io/git-url-parse/](https://blood-libs.github.io/git-url-parse/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.070 ms | 0.823 ms | **Blood 11.71× faster** |
| WASM32 `Oz` gz | 6.1 KiB | 101.1 KiB | -94% |
| Native ELF / RSS | 163.4 KiB / 1692 KiB | 564.1 KiB / 2224 KiB | -71% ELF |
| LLVM Tests | 38/38 passed (0.82s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Git URL parser, normalizer, and hosting provider
metadata extractor** in pure **Blood `v0.0.26`** with full semantic parity
against [`tjtelan/git-url-parse-rs`](https://github.com/tjtelan/git-url-parse-rs)
(`git-url-parse 0.6.0`, `MIT`).

## Capabilities & Scope

- **Single-Pass LUT Byte Scanner (`lut.blood`, `parser.blood`):**
  - Parses all `git clone`-compatible URL forms without regular expressions or
    parser-combinator overhead: `https://`, `http://`, `ssh://`, `git+ssh://`,
    `ssh+git://`, `git://`, short `git:`, `ftp://`, `ftps://`, `file://`,
    SCP-like `git@host:owner/repo.git` and `host:owner/repo.git`, custom TCP
    ports (`0..=65535`), `user@` and `user:password@` authentication, and local
    relative/absolute Unix and Windows paths.
  - Enforces NUL-byte rejection (`FoundNullBytes`), non-empty path validation,
    port-range and non-numeric port checks (`InvalidPortNumber`), HTTP-only
    password validation (`InvalidPasswordUnsupported`), file-pattern validation
    (`InvalidFilePattern`), and RFC 3986 / WHATWG URL validation (`UrlParseError`).
- **Zero-Allocation Borrowed API (`types.blood`, `@budget(max_heap_allocs: 0)`):**
  - `parse_bytes([u8]) -> GitUrlRef` and `parse_ref(str) -> GitUrlRef` return
    stack-only byte spans directly over the caller's input with **0 heap
    allocations** on both success and error paths.
  - Zero-alloc `GitUrlRef.trim_auth()`, `format_into` (into a reusable
    `std.bytes.Bytes` buffer), `has_git_suffix()`, `scheme_class()`, and
    borrowed `*ProviderRef` extractors (including zero-alloc GitLab subgroup
    indexing via `subgroup_at`).
- **Ergonomic Owned API & Normalization (`types.blood`, `parser.blood`):**
  - `GitUrl.parse(str)` / `parse(str)`, `GitUrl.trim_auth()`,
    `GitUrl.to_str()` (printable display), and `GitUrl.parse_to_url(str)` /
    `normalize_url(str)` (converting SCP-like `git@host:owner/repo.git` to
    `ssh://git@host/owner/repo.git` and local paths to `file://...`).
- **Built-in & Extensible Hosting Providers (`provider.blood`):**
  - `GenericProvider` / `GenericProviderRef`: `owner/repo` extraction for
    GitHub, Bitbucket, Codeberg, Gitea, and self-hosted Git servers.
  - `GitLabProvider` / `GitLabProviderRef`: `owner`, nested `subgroup` chain of
    arbitrary depth, `repo`, and `fullname`.
  - `AzureDevOpsProvider` / `AzureDevOpsProviderRef`: `org`, `project`, `repo`,
    and `fullname` across HTTPS (`/_git/`) and SSH (`v3/`) URLs.
  - `GitProvider` trait + `GitUrl.provider_info<P: GitProvider>()` for custom
    provider implementations, plus host-based `detect_provider` (`ProviderKind`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles directly to native x86-64/arm64
  and freestanding `wasm32-unknown-unknown` with **0 host imports** (no `nom`,
  no `url` ICU tables, no regex engine).
- **Proven zero-allocation hot paths:** `@budget(max_heap_allocs: 0)` proofs in
  `budget_property_tests.blood` verify `0` heap allocations across URL parsing,
  all three provider extractors, auth trimming, reusable buffer formatting, and
  error paths.
- **Verified & fuzz-hardened:** 38 VM tests across `git_url_parse_tests.blood`
  (porting all upstream `parse.rs`, `provider.rs`, `trim_auth.rs`,
  `url_interop.rs`, and `examples/` vectors plus edge-case regressions) and
  `budget_property_tests.blood` (`@budget(max_heap_allocs: 0)` proofs,
  borrowed-vs-owned `std.Tape` equivalence properties, `trim_auth`/normalization
  invariants, and arbitrary-byte zero-trap fuzzing).

## Installation

Add `git_url_parse` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "git_url_parse", git: "https://github.com/Blood-Libs/git-url-parse", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Owned Parsing, Provider Extraction & Auth Trimming

```blood
let url: git_url_parse.GitUrl = git_url_parse.parse("git@github.com:tjtelan/git-url-parse-rs.git")?
assert url.scheme == .Some("ssh")
assert url.user == .Some("git")
assert url.host == .Some("github.com")
assert url.path == "tjtelan/git-url-parse-rs.git"

// Extract provider-specific metadata
let gh: git_url_parse.GenericProvider = url.provider_info<git_url_parse.GenericProvider>()?
assert gh.owner == "tjtelan"
assert gh.repo == "git-url-parse-rs"
assert gh.fullname() == "tjtelan/git-url-parse-rs"

// Normalize SCP URL to standard RFC 3986 form
assert url.to_url_str() == "ssh://git@github.com/tjtelan/git-url-parse-rs.git"

// Strip credentials safely for logging
let safe: git_url_parse.GitUrl = url.trim_auth()
assert safe.to_str() == "github.com:tjtelan/git-url-parse-rs.git"
```

### Zero-Allocation Borrowed Parsing (GitLab Subgroups & Azure DevOps)

```blood
let input: str = "https://gitlab.com/gitlab-org/sbom/systems/gitlab-core.git"
let parsed: git_url_parse.GitUrlRef = git_url_parse.parse_ref(input)?
let gl: git_url_parse.GitLabProviderRef = parsed.gitlab_provider(input)?
assert gl.owner_view(input) == "gitlab-org"
assert gl.repo_view(input) == "gitlab-core"
assert gl.subgroup_count == 2u64
```

## Parity & Coverage vs Upstream `git-url-parse 0.6.0`

| Capability | Upstream `git-url-parse 0.6.0` | `git_url_parse` `v0.1.0` |
|---|---|---|
| `GitUrl` schemes (`https`, `http`, `ssh`, `git+ssh`, `ssh+git`, `git:`, `git://`, `ftp`, `ftps`, `file`) | Yes | Yes (exact parity) |
| SCP-like SSH (`git@host:owner/repo.git`, `host:owner/repo.git`) | Yes | Yes |
| Local Unix & Windows paths (`../`, `./`, `/`, `~/`, `..\`, `c:\`) | Yes | Yes |
| `user`, `password`, `host`, `port`, `path`, `print_scheme`, `hint` | Yes | Yes |
| `trim_auth()` & `Display` (`to_str()`) | Yes | Yes |
| URL normalization (`parse_to_url` / `to_url_str` / `normalize_url`) | Yes (`url::Url`) | Yes (pure Blood RFC 3986 / WHATWG validator) |
| `GenericProvider`, `GitLabProvider` (subgroups), `AzureDevOpsProvider` | Yes | Yes (owned + zero-alloc `*Ref`) |
| Custom `GitProvider` trait (`provider_info<P>()`) | Yes | Yes |
| All 10 `GitUrlParseError` variants + NUL-byte guard | Yes | Yes |
| Zero-allocation borrowed parser (`@budget(max_heap_allocs: 0)`) | No (`String`/`Vec` allocs) | Yes (`parse_bytes`, `parse_ref`, `*ProviderRef`) |
| Zero-panic safety on `ssh://host` (empty path) & arbitrary bytes | Panics on `ssh://host` (`&path[1..]`) | Safe (`Err(InvalidPathEmpty)`), fuzz-proven |
| Freestanding `wasm32-unknown-unknown` (`0` external deps) | Pulls `nom` + `url` + ICU | Yes (`std` only, `caps: []`, `0` host imports) |

## Known Limitations

- Following upstream `git-url-parse 0.6.0`, query parameters (`?...`), fragment
  identifiers (`#...`), percent-encoding (`%20`), and bracketed IPv6 host
  literals (`[::1]`) are not part of the Git repository URL grammar; query and
  fragment tails terminate path scanning just as in upstream.
- Upstream `0.6.0`'s `short_git_scheme_check` matches any leading `"git:"`
  (including `"git://..."`, producing `scheme = Some("git")`, `host = None`,
  `path = "//host/..."`); `git_url_parse` preserves this exact upstream behavior
  for strict `0.6.0` parity.
- Non-ASCII Unicode alphanumeric classification covers major Latin, Greek,
  Cyrillic, Arabic, Hebrew, Devanagari, CJK, Hiragana, Katakana, and Hangul
  blocks rather than embedding full Unicode General Category tables, keeping
  binary and WASM sizes minimal.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `git-url-parse` 0.6.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4716268064103598941`), ABBA interleaving, and `5×` liveness gates. Full harness and all 300 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 292-git-url-parse Benchmark Workload (Git URL Parsing, Validation & Provider Extraction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.070 ms/call | 0.823 ms/call | **Blood 11.71× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1692 KiB | 2224 KiB | -24% |
| **Native ELF binary** (stripped release) | 163.4 KiB | 564.1 KiB | -71% |
| **Release build time** (cold) | 1.7s | 6.7s | 3.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.098 ms/call | 1.450 ms/call | **Blood 14.74× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 21.2 KiB / **8.0 KiB** | 291.5 KiB / 105.0 KiB | -92% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.1 KiB / **6.1 KiB** | 233.6 KiB / 101.1 KiB | -94% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (0.82s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 11.71× faster natively** (`0.070 ms` vs `0.823 ms`) and **Blood is 14.74× faster in WASM32** (-94% `Oz` gz), with `0 unsafe`, `caps: []`, -71% native ELF, and -24% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
