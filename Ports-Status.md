## Reported not running

* 2048
* Alien vs Predator
* Animal Crossing (GC port)
  * Black textures, unplayable.
  * This port is currently unreleased, this could change anytime.
* Braid
* Blossom Tales II
* Death Road to Canada
* Dicey Dungeons
  * Box64 fails looking for `libpulse`
* Doom 2 rpg
* Doom rpg
* DoomRL
* Doukutsu-rs
* Garden Story
* Gato Roboto
* Jazz2
* Luftrausers
* Mina the Hollower
* Revenge of the Titans
* Rocks N Diamonds
* smb1
* smbII
* smworld
* Sonic 1
* Sonic 2
* Sonic CD
* SRB2
* SRB2 Kart
* SteelAssault
* Steamworld Heist
* Super Mario 64 Co-Op DX
  * Incompatible Glibc (`GLIBC_2.34`/`GLIBCXX_3.4.29`)
* Super Metroid
* Tunics!
* Void Call

## Now running (weren't before)

* AM2R
  * Needs the 32-bit compatible version from [Jeod's Github](https://github.com/JeodC/RHH-Ports/tree/main/ports/released/gamemakerengine/am2r)
* Celeste
* Operius DX - patchscript fails due to incompatibility with ash shell. Free bundled version works fine (limited to arcade mode)
  * Should be fixed by [this PR](https://github.com/ben16w/minui-portmaster/pull/106)
  * We previously used [this diff](https://gist.github.com/Pobega/e9a0f509258eee42b1766a70031d00ba) on the patchscript to get it to work.
* Shredder's Revenge
* Stardew valley
* Super Hexagon
* To the moon

## Ports with other issues

* Dome Romantik - controls
* Haque - screen flickers
  * disabling the CRT shader in settings makes the flickering disappear.
* SMB1R - launcher needs modifications ([see this gist](https://gist.github.com/Pobega/6fd3fb48a81525591eb283f332b23b44))
  * May not be required anymore due to inclusion of bash.
