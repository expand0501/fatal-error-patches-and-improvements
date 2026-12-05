# Fatal Error PDA Icon Fix

Standalone patch for Ncenka's Fatal Error 1.7.9.6, with either the 1x1 or
2x1 installer icon option. GRIP's later DLTX config previously overrode the
textures, crops, and scale of several Fatal Error PDAs. The patch includes the
selected Fatal Error PDA icon config again after that override and sets the
matching scale to 1 (fixed DLTX value). The three looted PDAs need an explicit
texture because Fatal Error's original options rely on parent inheritance,
while GRIP adds a texture directly to each looted section. The 2x1 include
also reapplies Fatal Error's detector artwork from the same option.

In-game check: with the patch enabled after Fatal Error, restart, open New Game
and compare PDA (Version 0.1) with a matchbox. In 1x1, the icon uses one full
cell and is comparable in size. In 2x1, the horizontal icon is two cells wide
and one cell tall. Repeat for the MilDEF DB6M and MT-55 Kulon in the debug
spawner and inventory. Verify the HP iPAQ at Petrenko, PDA 1/2/3 in the
Devices crafting category, and a looted PDA use Fatal Error artwork at the
selected size. The `v34 - fatal error mod setup` screenshot confirmed the
HP iPAQ uses Fatal Error's name and GRIP's old art. In-game verification of
0.1.2 is pending.
