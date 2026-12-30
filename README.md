# bdk — Bob Development Kit

**BDK is Robert Pelloni's full-stack development kit**: a super-toolkit, a safe language, a window manager/shell, and a secure OS, built in strict order on a family of unified libraries. A project of United Beats Technology Company (United Beats LLC).

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18–21, 2026). Every layer and every category library below exists as a repository of pinned reference submodules, live-verified at staging, read back with zero pin mismatches.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in the program is under active development.

## The stack (strict order)

1. **bobtk** (display name **bobui**) — the super toolkit: the bcs/bqt/bgtk line unified, with blib absorbed (Dec 18, 2026). The Dec 16, 2026 split also produced the standalone omni family: omniaudio, omnimesh, omniinput, bobsgame-native-bridge (all currently paused by declaration).
2. **blang** — the safe language: the C++/Java union seed — one memory model, per-language front ends, merged commons as its standard library.
3. **bobwm** — the window manager / shell layer, built on bobtk; home of the Explorer redo's shell surface, behind a clean-room wall (the private Explorer corpora — 19045 and 26100, Ghidra-complete and decomp-tested Dec 20, 2026 — never enter any repository).
4. **bobos** — the secure OS: shell = bobwm, toolkit = bobtk, systems language = blang.

**boblibs** is the general library of the family — **name settled by Robert on Dec 30, 2026**: boblibs (general) and **bobsgamelibs** (the game library, renamed from bobgamelib the same day), both inside BDK. The Dec 22, 2026 architecture spec defines the system: the category family below as its reference stratum (S1), a contract layer (S2 — **authorized Dec 30, 2026**; its home is the `boblibs` repository, first contract landed) and combination manifests/profiles (S3: engine 2D / 2.5D / 3D / photorealistic) above it.

## The library family (25 category repos + bobcoin + bobui)

One repo per domain, each combining that domain's major libraries as pinned reference submodules — "the libs for the other software eventually":

bobmath · bobtoolkit · bobsound · bobgpu · bobsgamelibs · bobnet · bobzip · bobcrypt · bobgfx · bobdb · bobai · bobmedia · bobdoc · bobtest · bobbuild · bobdemo · bobcodec · bobimage · bobfont · bobtext · bobkernel · bobdriver · bobprint · bobmem · bobgl — plus **bobcoin** (UnitedBeatsLLC; the meme-token experiment, a family member by Robert's direction, not a library) and **bobui** (the bobtk line's display name, not a separate repo).

## Program record

The program's registry, audits, and seam agreements are held by the BDK hub lane (split registry, Dec 16–29, 2026). Key standing facts: nothing in the program is deleted — superseded repos are archived (blib); Microsoft binaries and decompilation material stay behind the clean-room wall; every staging claim in the program was verified by read-back.

## License

No LICENSE file in this repository as of Dec 29, 2026. Member repositories state their own license position; pinned upstreams carry their own licenses.
