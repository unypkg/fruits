# unypkg/fruits

Centralized binary package releases for `unypkg` / `unynux` (v2).

## Release & Asset Layout
Each package version is published under an immutable tag `<pkg>-<ver>-<rev>` (for example, `php-8.4.15-1` or `zstd-1.6.0-1`) with split `.tar.zst` archives:

- `<pkg>-<ver>-<rev>.tar.zst` — runtime files (`bin/`, `lib/*.so*`, `dep/`, `meta/`, `etc/`, runtime `share/`)
- `<pkg>-dev-<ver>-<rev>.tar.zst` — development files (`include/`, `lib/pkgconfig/`, `share/pkgconfig/`, `share/aclocal/`, `lib/cmake/`, `*.a`, `*.la`), when present
- `<pkg>-doc-<ver>-<rev>.tar.zst` — documentation (`share/man/`, `share/doc/`, `share/info/`), when present
- `<pkg>-<ver>-<rev>.sha256` — SHA-256 checksums for all assets in the release

Direct download URL (no GitHub API calls):
`https://github.com/unypkg/fruits/releases/download/<pkg>-<ver>-<rev>/<asset>`
