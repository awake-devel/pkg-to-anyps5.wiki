# Command Line Reference

```text
pkg-to-anyps5 <package.pkg> <output-dir> [options]
pkg-to-anyps5 <package.pkg> --list
```

| Option | Effect |
|---|---|
| `--list` | Print the package's files and sizes and write nothing. The output directory is not needed. |
| `--executables-only` | Write `source/` only: `eboot.bin` and every module, unwrapped to ELF. Takes seconds instead of a full copy. |
| `--jobs <n>` | Number of files decoded at once (default 4). Each file is decoded on one thread at about 55 MB/s, so more jobs help on large games if your disk keeps up. |
| `--only <path>` | Write only the `app0/` files at or under `<path>` (a file or a folder, relative to the game root). Repeatable. Executables in `source/` are always written. |
| `--relink <build-dir>` | After extracting, run `<build-dir>/core/relinker/relinker` (`relinker.exe` on Windows) on `source/eboot.bin` to make `app.elf`, and copy `<build-dir>/core/libs/libs/*.prx` into `libs/`. |
| `--module-dir <dir>` | With `--relink`: also convert the modules in this package directory that the game loads at run time, such as Unity's `Media/Plugins`. Needs a relinker that supports `--module-dir`. Repeatable. |
| `--windows` | With `--relink`: produce `app.exe` for Windows instead of `app.elf`. |
| `-h`, `--help` | Print the help. |
| `-V`, `--version` | Print the version. |

## Rules

- `--windows` and `--module-dir` need `--relink`.
- `--only` and `--executables-only` cannot be combined (`--executables-only` writes no `app0/` files).
- `--list` cannot be combined with `--executables-only` or `--relink`.

## Exit status

| Code | Meaning |
|---|---|
| 0 | Success (also for `--help` and `--version`) |
| 1 | Usage error: unknown option, missing argument, invalid combination |
| 2 | The package could not be read or written; the message says why (see [[Troubleshooting]]) |

## Examples

```sh
# Check a couple of files without copying the whole game
pkg-to-anyps5 game.pkg out --only Media/StreamingAssets --only sce_sys/param.json

# A Unity game whose plugins are loaded at run time
pkg-to-anyps5 game.pkg out --relink ~/AnyPS5/build --module-dir Media/Plugins

# A Windows build, with 8 files decoded at once
pkg-to-anyps5 game.pkg out --relink ~/AnyPS5/build --windows --jobs 8
```
