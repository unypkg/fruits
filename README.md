# unypkg/fruits

> *The harvest: immutable, split binary packages.*

Centralized binary package releases for [`unypkg`](https://github.com/unypkg/unypkg) and `unynux`, grown from [`unypkg/tree`](https://github.com/unypkg/tree) on [`unypkg/root`](https://github.com/unypkg/root) and indexed in [`harvest/fruits.idx`](https://github.com/unypkg/tree/blob/main/harvest/fruits.idx).

## Release & Asset Layout

Each package version is published under an immutable tag `<pkg>-<ver>-<rev>` (for example, `zstd-1.6.0-4` or `rclone-1.76.0-1`) with split `.tar.zst` archives:

- **`<pkg>-<ver>-<rev>.tar.zst`** — runtime files (`bin/`, `lib/*.so*`, `dep/`, `meta/`, `etc/`, runtime `share/`)
- **`<pkg>-dev-<ver>-<rev>.tar.zst`** — development files (`include/`, `lib/pkgconfig/`, `share/pkgconfig/`, `share/aclocal/`, `lib/cmake/`, `*.a`, `*.la`), when present
- **`<pkg>-doc-<ver>-<rev>.tar.zst`** — documentation (`share/man/`, `share/doc/`, `share/info/`), when present
- **`<pkg>-<ver>-<rev>.sha256`** — SHA-256 checksums for all assets in the release

Direct download URL (no GitHub API calls required):

```text
https://github.com/unypkg/fruits/releases/download/<pkg>-<ver>-<rev>/<asset>
```
