# Installation

## Download a binary (easiest)

Get the archive for your system from the [releases page](https://github.com/awake-devel/pkg-to-anyps5/releases):

| System | File |
|---|---|
| Windows (64-bit) | `pkg-to-anyps5-<version>-windows-x86_64.zip` |
| Linux (x86_64) | `pkg-to-anyps5-<version>-linux-x86_64.tar.gz` |
| Linux (ARM64) | `pkg-to-anyps5-<version>-linux-aarch64.tar.gz` |
| macOS (Apple silicon) | `pkg-to-anyps5-<version>-macos-aarch64.tar.gz` |

`SHA256SUMS.txt` lists the checksum of each archive. The Linux binaries are statically linked and run on any distribution.

**Windows.** Unzip the archive, open *PowerShell* or *Terminal* in that folder, and run:

```powershell
.\pkg-to-anyps5.exe --version
.\pkg-to-anyps5.exe D:\games\game.pkg D:\games\out
```

Windows SmartScreen may warn about an unsigned download; choose *More info → Run anyway* if you trust the release.

**Linux and macOS.**

```sh
tar xzf pkg-to-anyps5-*-linux-x86_64.tar.gz
cd pkg-to-anyps5-*/
./pkg-to-anyps5 --version
```

On macOS, if the system refuses to open it, run `xattr -d com.apple.quarantine pkg-to-anyps5` once.

## Requirements

- **Disk space.** A full extraction needs about as much space as the *unpacked* game, which can be much larger than the `.pkg` (a 93 GB package unpacks to 134 GiB). Check with `--list` first, see [[Quick Start]].
- **AnyPS5** (optional): a built checkout of [AnyPS5](https://github.com/boykopovar/AnyPS5) if you want `--relink`.
- **Rust 1.88 or newer**, only if you build from source. Install it with [rustup](https://rustup.rs/).

## Install with Cargo

```sh
cargo install --git https://github.com/awake-devel/pkg-to-anyps5
pkg-to-anyps5 --version
```

This puts the binary in `~/.cargo/bin`, which rustup adds to your `PATH`.

## Build from a clone

```sh
git clone https://github.com/awake-devel/pkg-to-anyps5
cd pkg-to-anyps5
cargo build --release
./target/release/pkg-to-anyps5 --help
```

## Updating

Download the newer release, or run the same `cargo install --git …` command again with `--force`, or `git pull && cargo build --release` in your clone.

Next: [[Quick Start]]
