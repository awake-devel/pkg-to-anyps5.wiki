# Running with AnyPS5

[AnyPS5](https://github.com/boykopovar/AnyPS5) converts PS5 executables into programs that run on a PC. It works on *plain ELF* files plus the game's modules. A package stores those as fake-signed SELF files inside a compressed filesystem, which is the gap this tool fills.

## Building AnyPS5

Follow AnyPS5's own instructions. This tool expects these two paths inside the build directory you pass to `--relink`:

- `core/relinker/relinker` (`relinker.exe` on Windows): the relinker binary
- `core/libs/libs/*.prx`: the system libraries the converted game loads

If either is missing, the error names the path it looked for.

## Relinking by hand

`--relink` only saves typing. The equivalent manual steps are:

```sh
pkg-to-anyps5 game.pkg out
~/AnyPS5/build/core/relinker/relinker out/source/eboot.bin out/app.elf
mkdir -p out/libs && cp ~/AnyPS5/build/core/libs/libs/*.prx out/libs/
chmod +x out/app.elf
```

Running by hand is useful when you want to pass extra relinker options.

## Unity games

Unity games ship part of their code as modules outside `sce_module/`:

- `Media/Modules/*.prx` are imported by the executable. The relinker finds and converts them automatically.
- `Media/Plugins/*.prx` are loaded at run time without being imported. Pass `--module-dir Media/Plugins` so the relinker converts them too (this needs an AnyPS5 relinker with `--module-dir` support).

## Windows

`--windows` asks the relinker for `app.exe`. You can extract and relink on Linux and copy the whole output folder (`app.exe`, `libs/`, `app0/`) to Windows. pkg-to-anyps5 also runs natively on Windows. There, `--relink` needs a Windows build of AnyPS5's relinker (`core/relinker/relinker.exe`).

## When the game stops

A game that stops at load time with an unimplemented system call or library function (for example `_umtx_op` or `sceHttpSetAuthInfoCallback`) is a limitation of AnyPS5's coverage, not an extraction problem. Report it to AnyPS5 with the function name.
