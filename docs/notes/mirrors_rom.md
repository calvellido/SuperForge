# A WRAM claim that copies bank 0's ROM window (`mirrors_rom`)

On an SA-1 cart (or any game that moves its working memory above `$2000`),
code can run with DB = `$7E` to reach WRAM above `$2000` with absolute
addressing: a pool of game objects, for instance. That keeps every access as
fast as low WRAM's, where long addressing costs a cycle each and `stz` has no
long form at all.

The catch is bank 0's ROM tables. With DB = `$7E`, an absolute read of a
table at `$8000-$FFFF` lands in WRAM (`$7E:8000-$FFFF`), not in ROM. The
cheap fix is to copy the ROM window there once (a block move at boot), so the
same reads see the same bytes.

## The option

Declare the copy as a pinned WRAM claim with `mirrors_rom = true`:

```toml
[[claims.wram]]
name = "rom_copy"
bytes = 32768            # bank 0's $8000-$FFFF
at = 0x8000
mirrors_rom = true
```

- **Where it may sit:** only pinned inside `$8000-$FFFF` (`at` plus `bytes`
  at most `$10000`), and only as a WRAM claim; not a boost claim. Anything
  else is refused when the feature loads.
- **What `no_literals` checks:** the claim's bare 16-bit range is the ROM's
  own. Code there reads ROM labels through the copy, never hand-written WRAM
  addresses. So a 16-bit immediate in `$8000-$FFFF` (`#$FFFF`, `#$8000`,
  `#$C000`: masks and float words) is not reported as a narrated address. The
  long `$7E8000-$7EFFFF` form still is.
- **The symbol map** carries `"mirrors_rom": true` on the placement, which
  is how `no_literals` sees it.

Without the flag, a copy declared as an ordinary claim makes every such mask
in the game a finding (72 in the game that needed this), and leaving the copy
undeclared would hide 32 KB of WRAM from the allocator.

## Tests

`tests/test_bytes_pin.py`: the placement rules, wram only, and the narrowed
gate (`_allocated_hit` on the bare and the long form, beside an ordinary pinned
claim).
