# unypkg/fruits

> *The harvest: immutable, split binary packages.*

Centralized binary package releases for [unypkg](https://github.com/unypkg/unypkg), grown from [unypkg/tree](https://github.com/unypkg/tree) on [unypkg/root](https://github.com/unypkg/root) and indexed in [fresh-fruits.idx](https://github.com/unypkg/tree/blob/main/harvest/fresh-fruits.idx) and [stored-fruits.idx](https://github.com/unypkg/tree/blob/main/harvest/stored-fruits.idx).

## Release & Asset Layout

Each package version is published under a release tag (`<pkg>-<ver>-<rev>`, such as `zstd-1.6.0-4` or `rclone-1.76.0-1`) with split `.tar.zst` archives:

| Asset | Contents |
| :--- | :--- |
| `<pkg>-<ver>-<rev>.tar.zst` | Run files (`bin/`, `lib/*.so*`, `dep/`, `meta/`, `etc/`, runtime `share/`). |
| `<pkg>-dev-<ver>-<rev>.tar.zst` | Development files (`include/`, `lib/pkgconfig/`, `share/pkgconfig/`, `lib/cmake/`, `*.a`), when present. |
| `<pkg>-doc-<ver>-<rev>.tar.zst` | Documentation (`share/man/`, `share/doc/`, `share/info/`), when present. |
| `<pkg>-src-<ver>-<rev>.tar.zst` | Upstream source archive, when present. |
| `<pkg>-<ver>-<rev>.sha256` | SHA-256 checksums for all assets in the release. |

Direct download URL (no GitHub API calls required):

```text
https://github.com/unypkg/fruits/releases/download/<pkg>-<ver>-<rev>/<asset>
```

## Ecosystem

- **[unypkg/root](https://github.com/unypkg/root)** — *the roots*: bootstrap toolchain and `/uny` base rootfs (`seedling`, `sapling`, `trunk`).
- **[unypkg/tree](https://github.com/unypkg/tree)** — *the branches & buds*: package recipes, build tooling, and harvest indices.
- **[unypkg/fruits](https://github.com/unypkg/fruits)** — *the harvest*: centralized split `.tar.zst` binary packages.
- **[unypkg/unypkg](https://github.com/unypkg/unypkg)** — *the gardener*: `unyp` and `unyc`.
