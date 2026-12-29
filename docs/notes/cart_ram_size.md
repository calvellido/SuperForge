# A cart's RAM size covers its highest claimed byte

The cart header's RAM size byte (`$FFD8`) comes from the claims: for an SA-1
cart, BW-RAM; for a battery cart, SRAM. It was the smallest `1024 << N` at
least the claims' **summed** sizes.

A claim pinned with `at` above a gap still has to exist on the cart. A 4 KiB
BW-RAM claim pinned at `$41:0000` (offset `$10000`) summed to 4 KiB, so the
header declared 4 KiB of BW-RAM. On such a cart, `$41:0000` mirrors
`$40:0000`, so the pinned claim silently shared bytes with whatever sat at the
bottom of BW-RAM.

The size now covers the **highest claimed byte** (`max(start + size)` over
the class's placements). Packed claims start at 0 and sit end to end, so a
composition without pins declares exactly what it did before. The emitted
comment's "B demanded" figure is that extent too.

## Tests

`tests/test_sa1_cart.py::test_a_pinned_bwram_claim_sizes_the_cart_to_cover_it`:
a 4 KiB claim pinned at `$41:0000` declares 128 KiB (`$FFD8 = $07`).
`tests/test_c2_sram_class.py` keeps passing unchanged (no pins there).
