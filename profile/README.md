<table role="presentation">
  <tr>
    <td>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="./assets/logo.png">
        <img alt="" src="./assets/logo.png" width="115">
      </picture>
    </td>
    <td>
      <strong>s3m — Stream to S3-compatible storage</strong><br>
      <sub>Resumable multipart • STDIN pipes • Zstd &amp; AEAD • Object Lock • Rust</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/s3m/s3m/actions/workflows/build.yml"><img src="https://github.com/s3m/s3m/actions/workflows/build.yml/badge.svg" alt="Test &amp; Build"></a>
  <a href="https://codecov.io/gh/s3m/s3m"><img src="https://codecov.io/gh/s3m/s3m/graph/badge.svg?token=Y2BQJUGPJ5" alt="codecov"></a>
  <a href="https://crates.io/crates/s3m"><img src="https://img.shields.io/crates/v/s3m.svg" alt="s3m on crates.io"></a>
  <a href="https://crates.io/crates/s3m-core"><img src="https://img.shields.io/crates/v/s3m-core.svg?label=s3m-core" alt="s3m-core on crates.io"></a>
  <a href="https://github.com/s3m/s3m/pkgs/container/s3m"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fs3m%2Fs3m%2Freleases%2Flatest&query=%24.tag_name&label=ghcr.io%2Fs3m%2Fs3m&logo=docker&logoColor=white&color=0B6FD1" alt="Container image"></a>
  <a href="https://github.com/s3m/s3m/blob/main/LICENSE"><img src="https://img.shields.io/crates/l/s3m.svg" alt="License"></a>
</p>

---

**s3m** is a fast, low-footprint **CLI and Rust library** for reliably storing files and live data streams in **S3-compatible object storage** (AWS S3, Cloudflare R2, Backblaze B2, MinIO, RustFS, and more).

Built for resource-constrained environments and critical workloads like database backups, `s3m` resumes interrupted multipart file uploads, streams directly from `STDIN` without staging full archives on disk, and supports on-the-fly Zstandard compression, ChaCha20-Poly1305 encryption, and S3 Object Lock (WORM).

## How it works

`s3m` runs as a single static binary backed by the reusable [`s3m-core`](https://crates.io/crates/s3m-core) crate, reading named hosts from `~/.config/s3m/config.yml` and persisting local resumable upload state under `~/.config/s3m/streams` (or `$S3M_HOME`).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
    <img alt="s3m architecture: Rust CLI and s3m-core handling resumable multipart file uploads, live STDIN/Zstd/AEAD streams, Object Lock, and S3 operations" src="./assets/architecture-light.svg" width="760">
  </picture>
</p>

- **Resumable file uploads:** Hashes regular files (up to 5 TiB) with BLAKE3, tracks multipart state locally, retries transient failures, and skips unchanged files verified against the remote `ETag`.
- **Live streams & transforms:** Pipe `pg_dump`, `mariadb-dump`, or `tar` straight via `--pipe` with optional Zstandard compression (`--compress`) and streaming ChaCha20-Poly1305 encryption (`enc_key`).
- **Object Lock & S3 operations:** Full WORM retention and legal-hold support alongside `ls`, `get`, batch/recursive `rm`, `du`, presigned `share` URLs, `acl`, `streams`, `monitor` (Prometheus / InfluxDB), and `--json` output.
- **Library & container ready:** Embed the CLI-free [`s3m-core`](https://crates.io/crates/s3m-core) crate directly in Rust applications, or run the multi-arch distroless image (`ghcr.io/s3m/s3m`) in Docker and Kubernetes image volumes.

## Repositories & links

| Resource | Description |
| --- | --- |
| [Documentation (`s3m.stream`)](https://s3m.stream) | Install, `config.yml`, upload paths, Object Lock, monitoring & CLI reference |
| [`s3m/s3m`](https://github.com/s3m/s3m) | Core Rust CLI and [`s3m-core`](https://crates.io/crates/s3m-core) S3 client / streaming library |
| [`s3m/docs`](https://github.com/s3m/docs) | VitePress documentation website source |
| [Container Image (`ghcr.io/s3m/s3m`)](https://github.com/s3m/s3m/pkgs/container/s3m) | Multi-arch (`linux/amd64`, `linux/arm64`) distroless static image with provenance attestation |
| [Crates.io (`s3m`)](https://crates.io/crates/s3m) · [`s3m-core`](https://crates.io/crates/s3m-core) · [API docs](https://docs.rs/s3m-core) | Published CLI and library crates |
| [Releases](https://github.com/s3m/s3m/releases) · [Changelog](https://github.com/s3m/s3m/blob/main/CHANGELOG.md) · [Issues](https://github.com/s3m/s3m/issues) | Prebuilt binaries, release history, and issue tracker |

## License

Released under the [BSD-3-Clause](https://github.com/s3m/s3m/blob/main/LICENSE) license.
