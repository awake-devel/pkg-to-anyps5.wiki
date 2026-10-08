# Installation

## Requirements

- **Linux.** The tool reads the package with positional reads from `std::os::unix`. It does not build on Windows or macOS (WSL2 works).
- **Rust 1.88 or newer.** Install it with [rustup](https://rustup.rs/) if `cargo --version` is missing or older.
- **Disk space.** A full extraction needs about as much space as the *unpacked* game, which can be much larger than the `.pkg` (a 93 GB package unpacks to 134 GiB). Check with `--list` first, see [[Quick Start]].
- **AnyPS5** (optional): a built checkout of [AnyPS5](https://github.com/boykopovar/AnyPS5) if you want `--relink`.

There are no other dependencies: the tool uses only the Rust standard library.

## Install from GitHub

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

Run the same `cargo install --git …` command again with `--force`, or `git pull && cargo build --release` in your clone.

Next: [[Quick Start]]
