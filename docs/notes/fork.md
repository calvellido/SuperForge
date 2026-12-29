# What this fork adds

This fork carries changes a game built on SuperForge needed. Each is small
and opt-in, and a game that doesn't use it builds exactly as on upstream.
They are kept here rather than proposed upstream.

| Change | Note | Since |
|---|---|---|
| `[vblank_measured]`: a game's measured VBlank peak decides instead of the declared sum | [vblank_measured.md](vblank_measured.md) | 2026-12-28 |
| `mirrors_rom`: a pinned WRAM claim that copies bank 0's ROM window | [mirrors_rom.md](mirrors_rom.md) | 2026-12-29 |
| A cart's RAM size covers its highest claimed byte (SA-1 BW-RAM, battery SRAM) | [cart_ram_size.md](cart_ram_size.md) | 2026-12-29 |

## Branches

- `mirrors-rom`: all three changes, in that order. This is the one to build
  against.
- `vblank-measured`: the first change alone.

## Running the tests here

Run the suite with `LANG=C`: one test (`test_batch_union`) reads `make`'s
English error message. Two clip-provenance tests
(`test_gif_provenance[alpenglow*]`) depend on the numpy version that builds
`alpenglow`, and fail on numpy 2.6 with or without these changes.
