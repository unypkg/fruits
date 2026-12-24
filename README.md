# unypkg/fruits

> *The harvest: immutable, split binary packages.*

Centralized binary package releases for [unypkg](https://github.com/unypkg/unypkg), grown from [unypkg/tree](https://github.com/unypkg/tree) on [unypkg/root](https://github.com/unypkg/root) and indexed in [fresh-fruits.idx](https://github.com/unypkg/tree/blob/main/harvest/fresh-fruits.idx) and [stored-fruits.idx](https://github.com/unypkg/tree/blob/main/harvest/stored-fruits.idx).

## Release & Asset Layout

Each package version is published under a release tag (`<pkg>-<ver>-<rev>`, such as `zstd-1.6.0-4` or `rclone-1.76.0-1`) with split `.tar.zst` archives:

| Asset | Contents |
| :--- | :--- |
| `<pkg>-<ver>-<rev>.tar.zst` | Run files (`bin/`, `lib/*.so*`, `dep/`, `meta/`, `etc/`, runtime `share/`). |
| `<pkg>-<split>-<ver>-<rev>.tar.zst` | Optional per-library or component split archives declared via `uny_lib_splits` (e.g., `lib`, `lib-gcc`, `lib-stdcxx`). |
| `<pkg>-dev-<ver>-<rev>.tar.zst` | Development files (`include/`, `lib/pkgconfig/`, `share/pkgconfig/`, `share/aclocal/`, `lib/cmake/`, `*.a`), when present. |
| `<pkg>-doc-<ver>-<rev>.tar.zst` | Documentation (`share/man/`, `share/doc/`, `share/info/`), when present. |
| `<pkg>-src-<ver>-<rev>.tar.zst` | Upstream source archive, when present. |
| `<pkg>-<ver>-<rev>.sha256` | SHA-256 checksums for all assets in the release. |

Direct download URL (no GitHub API calls required):

```text
https://github.com/unypkg/fruits/releases/download/<pkg>-<ver>-<rev>/<asset>
```

## Ecosystem

| Repository                                            | Role                                                                                                                    |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| [`unypkg/root`](https://github.com/unypkg/root)       | _The roots_: bootstrap toolchain and `/uny` base rootfs (`seedling`, `sapling`, `trunk`).                               |
| [`unypkg/tree`](https://github.com/unypkg/tree)       | _The branches & bloom_: split package recipes (`bloom/`), build/DAG tooling (`tend/`), and signed indices (`harvest/`). |
| [`unypkg/pollen`](https://github.com/unypkg/pollen)   | _The pollen_: immutable, reproducible vendored source tarballs (GitHub Releases archive).                               |
| [`unypkg/fruits`](https://github.com/unypkg/fruits)   | _The harvest_: centralized, immutable split `.tar.zst` binary packages and `.sha256` checksums.                         |
| [`unypkg/unypkg`](https://github.com/unypkg/unypkg)   | _The gardener_: pure POSIX `sh` package manager (`unyp`) and chroot runner (`unyc`).                                    |
| [`unypkg/.github`](https://github.com/unypkg/.github) | _Org profile_: GitHub organization banner and profile README.                                                           |
