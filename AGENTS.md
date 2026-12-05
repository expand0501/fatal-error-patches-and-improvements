# Fatal Error PDA Icon Fix

Standalone patch for Ncenka's Fatal Error 1.7.9.6. In both Fatal Error atlas
options the starter, MilDEF DB6M and MT-55 Kulon use their own standard-
resolution icon keys but inherit the scale from `device_pda_1`, `device_pda_3`
and `device_pda_milspec` respectively. Kos' GRIP sets those parent scales to 2.
Set the three affected sections to scale 1 (fixed DLTX value). The GETAC and
its looted variant inherit the corrected scale through `device_pda_0`.
GRIP's own 2x2 texture crops continue to use scale 2 and display as 1x1.

In-game check: with the patch enabled after Fatal Error, restart, open New Game
and compare PDA (Version 0.1) with a matchbox. In 1x1, the icon uses one full
cell and is comparable in size. In 2x1, the horizontal icon is two cells wide
and one cell tall. Repeat for the MilDEF DB6M and MT-55 Kulon in the debug
spawner and inventory. Verify PDA 2.0 still shows its full-size GRIP icon in
the same grid. The screenshot in `v34 - fatal error mod setup` shows the
MilDEF DB6M half-size with 0.1.0. In-game verification of 0.1.1 is pending.
