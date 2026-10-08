# Quick Start

This walk-through takes a debug package `game.pkg` to a running game. Replace `~/AnyPS5/build` with the build directory of your AnyPS5 checkout.

## 1. Look inside the package

```sh
pkg-to-anyps5 game.pkg --list
```

This writes nothing. It prints the content ID, the outer and inner filesystem details, and every file with its size:

```text
package     game.pkg
content ID  XX0000-XXXX00000_00-XXXXXXXXXXXXXXXX
FIH         format 3, PFS 0x10000+0x...
outer PFS   5 inodes, block size 0x10000, seed PPRPLAIN-NOAUTH!
inner image 7.74 GiB logical in … blocks (… stored, … Kraken, … sparse)
files       2144 under uroot, 7.74 GiB
        37725424  eboot.bin
        ...
```

The `files` line tells you how much disk space a full extraction needs.

## 2. Try the executables first (seconds)

```sh
pkg-to-anyps5 game.pkg out --executables-only --relink ~/AnyPS5/build
```

This unwraps only `eboot.bin` and the modules, then runs the relinker. If this step fails, a full copy would fail too, and you only spent a few seconds finding out.

## 3. Extract everything

```sh
pkg-to-anyps5 game.pkg out --relink ~/AnyPS5/build
```

On a 2.4 GB package this takes about 15 to 25 seconds; large games take minutes and print progress every 4 GiB.

## 4. Run it

```sh
cd out
./app.elf
```

How far a game gets depends on AnyPS5's coverage of the PS5 system libraries, not on this tool. See [[Running with AnyPS5]].

## Re-running

The tool writes into the output directory and overwrites files with the same name. Use a fresh directory (or delete the old one) after a failed run, because files finished before the error stay behind.
