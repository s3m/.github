<p align="center">
  <a href="https://s3m.stream">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://s3m.stream/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://s3m.stream/logo.png">
      <img src="https://s3m.stream/logo.png" alt="s3m" width="96">
    </picture>
  </a>
</p>

<h1 align="center">s3m</h1>

<p align="center">
  <strong>Stream files and live data to S3-compatible object storage.</strong>
</p>

<p align="center">
  <a href="https://s3m.stream"><img src="https://img.shields.io/badge/docs-s3m.stream-blue" alt="Documentation"></a>
  <a href="https://crates.io/crates/s3m"><img src="https://img.shields.io/crates/v/s3m.svg?label=s3m" alt="s3m on crates.io"></a>
  <a href="https://crates.io/crates/s3m-core"><img src="https://img.shields.io/crates/v/s3m-core.svg?label=s3m-core" alt="s3m-core on crates.io"></a>
  <a href="https://github.com/s3m/s3m/pkgs/container/s3m"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fs3m%2Fs3m%2Freleases%2Flatest&query=%24.tag_name&label=ghcr.io%2Fs3m%2Fs3m&logo=docker&logoColor=white&color=blue" alt="Container image"></a>
  <a href="https://github.com/s3m/s3m/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-BSD--3--Clause-lightgrey" alt="BSD-3-Clause License"></a>
</p>

---

**s3m** is a fast, low-footprint Rust CLI and reusable library ([`s3m-core`](https://crates.io/crates/s3m-core)) for reliably storing files and live streams in S3-compatible object storage — AWS S3, Cloudflare R2, Backblaze B2, MinIO, RustFS, and more.

Built for constrained environments and critical workloads such as database backups, `s3m` keeps memory usage minimal, resumes interrupted multipart file uploads, and streams directly from `STDIN` without staging full archives on disk.

## Highlights

- **Resumable multipart uploads** — Tracks local stream state for regular files (up to 5 TiB) so interrupted uploads resume where they left off, and skips unchanged files verified against the remote `ETag`.
- **Live streaming (`--pipe`)** — Pipe output from `pg_dump`, `mariadb-dump`, `tar`, or any command directly to S3 without writing the full archive to disk.
- **Compression & encryption** — On-the-fly Zstandard compression (`--compress`) and streaming ChaCha20-Poly1305 encryption configured per host (`enc_key`).
- **S3 Object Lock (WORM)** — Create Object Lock buckets, set bucket default retention, and manage per-object retention and legal holds.
- **Day-to-day S3 operations** — `ls`, `get`, `rm` (batch and recursive prefix/bucket delete), `du`, `share` (presigned URLs), `acl`, `streams`, `monitor` (Prometheus / InfluxDB metrics), and `--json` output for scripting.
- **Embeddable Rust library** — [`s3m-core`](https://crates.io/crates/s3m-core) provides the S3 client (SigV4, typed errors, streaming uploads) and optional streaming engine without any CLI dependencies.
- **Distroless container image** — Multi-arch (`linux/amd64`, `linux/arm64`) static binary image at `ghcr.io/s3m/s3m`, usable with Docker and Kubernetes image volumes.

## Quick Start

```sh
# Install via Cargo (prebuilt binaries, deb/rpm, FreeBSD pkg, and container images are also available)
cargo install --locked s3m

# Upload a file (automatically uses resumable multipart upload for large files)
s3m backup.tar s3/my-bucket/backup.tar

# Stream from STDIN with Zstandard compression
pg_dump mydb | s3m --pipe --compress s3/backups/mydb.sql.zst
```

See the [installation](https://s3m.stream/install) and [configuration](https://s3m.stream/config) guides at **[s3m.stream](https://s3m.stream)** to set up `~/.config/s3m/config.yml`.

## Repositories

| Repository | Description |
| --- | --- |
| [**s3m/s3m**](https://github.com/s3m/s3m) | The `s3m` CLI and `s3m-core` library (Rust) |
| [**s3m/docs**](https://github.com/s3m/docs) | Documentation site powering [s3m.stream](https://s3m.stream) |

## Links

- **Documentation:** [s3m.stream](https://s3m.stream)
- **Releases & binaries:** [GitHub Releases](https://github.com/s3m/s3m/releases)
- **Container image:** [`ghcr.io/s3m/s3m`](https://github.com/s3m/s3m/pkgs/container/s3m)
- **Rust crates:** [`s3m`](https://crates.io/crates/s3m) · [`s3m-core`](https://crates.io/crates/s3m-core) ([API docs](https://docs.rs/s3m-core))
- **Issues & feedback:** [s3m/s3m/issues](https://github.com/s3m/s3m/issues)

---

Released under the [BSD 3-Clause License](https://github.com/s3m/s3m/blob/main/LICENSE).
