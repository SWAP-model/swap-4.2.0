# swap-4.2.0

Archived, unmodified **SWAP 4.2.0** Fortran source with a multi-compiler
[Meson](https://mesonbuild.com/) build. SWAP 4.2.0 is normally distributed as a
`.zip` via the [Wageningen University website](https://swap.wur.nl); this repo
packages it for automated workflows and, in particular, (re)produces the
reference ("oracle") binaries that the SWAP modernization
([SWAP-model/SWAP](https://github.com/SWAP-model/SWAP)) compares against in its
byte-identical regression suite.

This repo holds **source only** — the compiled binaries ship as **release
assets** (see below), so nothing downstream commits an executable.

## What's here

- `src/` — the pristine SWAP 4.2.0 physics (reads legacy ASCII `.swp/.crp/.dra`
  inputs), unmodified from the Wageningen 4.2.0 distribution.
- `meson.build` — build for three compilers, selected by `FC`:
  - **gfortran** (native Linux) → `swap420gf`, the regression **oracle**
    (statically linked, self-contained). Flags reproduce the historical
    `build_swap420gf.sh` exactly.
  - **ifx** (Intel, native Linux) → `swap420`.
  - **gcc/MinGW** (Windows cross) → `swap.exe`.
- TTUTIL 4.27 is pulled at configure time from
  [SWAP-model/ttutil](https://github.com/SWAP-model/ttutil) releases — the
  compiler-matching variant (`libttutil4.2.7-gfortran.a` for the gfortran build).

## Build

```bash
FC=gfortran meson setup builddir && meson compile -C builddir   # -> builddir/swap (swap420gf)
FC=ifx      meson setup builddir_ifx && meson compile -C builddir_ifx
```

The gfortran binary is the regression oracle. Its numeric output is identical to
the previous `swap420gf` (only the `* Generated at:` header timestamp differs),
verified against the full SWAP regression suite (18 pass / 2 xfail, unchanged).

## Releases

Each release (e.g. `v4.2.0`) attaches the compiled binaries as assets:
`swap420gf` (gfortran/Linux — the oracle), `swap420` (ifx/Linux), and `swap.exe`
(Windows). SWAP's regression suite downloads `swap420gf` from the pinned release
into a local cache (mirroring how this build pulls `libttutil` from the ttutil
releases) — no binary is committed anywhere.

A CI workflow to rebuild and publish all three variants per release is a planned
follow-up (the original build workflow is preserved in this repo's git history).

## License

SWAP 4.2.0 is distributed by Wageningen Environmental Research under the GNU
GPL v2 (TTUTIL under LGPL v2.1). The `LICENSE` file is carried over from the
4.2.0 distribution unchanged; refer to upstream for the authoritative terms.
