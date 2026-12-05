# Fatal Error PDA Icon Fix

Standalone patch for Ncenka's Fatal Error 1.7.9.6. The starter `device_pda_0`
inherits `inv_grid_scale = 2` from Kos' GRIP's `device_pda_1` override. Both
Fatal Error atlas options set the starter PDA's own texture and dimensions,
but omit the scale. The active inventory UI divides dimensions by that scale.
Set the starter PDA scale to 1 (fixed DLTX value).

In-game check: with the patch enabled after Fatal Error, restart, open New Game
and compare PDA (Version 0.1) with a matchbox. In 1x1, the icon uses one full
cell and is comparable in size. In 2x1, the horizontal icon is two cells wide
and one cell tall. Repeat in the inventory after loading a save. In-game
verification is pending.
