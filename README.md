# Mega Man 9: MiSTer FPGA enhanced port

A faithful port of Mega Man 9 to the MiSTer FPGA platform with many added features, targeting 128mb single SDRAM setups (Dual RAM setup compatible), by myself and Omorty.

This project targets the ARM cpu and FPGA fabric on the DE10-Nano, and utilizes both. 

**Mega Man is owned by Capcom, we own nothing.**

This project is fully LLM/AI coded, with about 200 hours of human QA so far by myself, Omorty, kandowontu, and others - and some custom spritework and soundtrack implementation done by myself.

**Bug/issue reports welcome.**

**New features:**

Simultaneous 240p output from Analog I/O board, and 1080p output from HDMI port.

Charge/Slide version of Mega Man separate from the Normal version with his own single player campaign.

Playable Bass mode from Mega Man 10, with new graphics to interact with different stage obstacles and enemies, including shield enemies. His shop is also implemented.

7 versions of Mega Man to pick from:

Mega Man 1&2 (Normal/default mode for 9)

Mega Man 3 - Slide, free moving Rush

Mega Man 4 - MM4 charge, Wire, Balloon

Mega Man 5 - MM5 charge, Super Arrow

Mega Man 6 - MM6 charge, Jet Adapter, Power Adapter 

Mega Man 7 - MM7 charge, Rush Super Adapter

Mega Man 8 - MM8 charge, Mega Ball, Laser shot, Arrow shot (shop items)

Upgraded Proto Man mode from the original game, now with his shop from Mega Man 10.

Playable Rockman 7FC Proto Man with shop.

Playable Rockman 7FC Bass with shop.

Playable Roll mode, based on Mega Man 6 (Jet adapter, Power adapter, MM6 charge shot, slide, broom melee). Comes equipped with Metal Blade standard, and has her own shop as well.

All 12 characters have access to Hero, Superhero, Special Stage, Time Attack, and Endless Attack modes with updated local record keeping, and Proto Man/Bass/Roll have their own story cutscenes and endings.

A toggle to switch between between Hornet Man or Honey Woman (prototype version).

Endless Attack mode EX: A toggleable option to add new content to endless attack mode from across the classic mega man series before Mega Man 9, all in 8-bit style.

Charge shot sound dimming option/toggle.

Slide command input on/off toggle (for use with dedicated slide/dash button)

W-tanks added to the shop.

Easily moddable streaming music system using wav files and a tracklist plain text file with loop indicators and loop sample positions provided. This frees up all in game sound channels for sound effects.

**To do:**

Bugtesting and fixes.

Completely implement Endless Attack EX mode.

Make one more mode for Mega Man, a true 1&2 mode with the 1/2/3/Magnet Beam items from the first and second games. The current 1&2 mode is only the regular campaign from 9 unchanged, it will be separated into "Normal" at the top of his character select list.

Completely backport the completed enhanced game to the original Wii for users who do not have access to a MiSTer FPGA system. 

**Credits:**

Capcom and it's staff over the years, for making the original Mega Man 9 and many other great games.

Mend for Rockman 7FC resources.

Mega Man Arena for sprite/music resources

MM8BDM for sprite/music resources

Wily Tower NES project for Genesis unit resources.

Isabelle Chiming, Triple Squid and Famitard for 2A03 music renditions. 

Metalwario64 for excellent custom sprite work all around. 

GregarLink10 for the Honey Woman sprite sheet.

KarakatoDzo for the Honey Woman ending sprite base.

IanDimas for Honey Woman cutscene base artwork.

Yorkieyt and HANSUNGKEE for the base Roll sprite sheet.

Madaz-kun for the Roll jet ski/wave rider base sprite.

Zynk Oxhyde for the title screen Roll artwork.

Scot Eaton/BleuVII for the Tango Jet sprites.

Sir Hoopsalot for Rockman & Forte boss sprites.

MarshadowSlime for masked Oil Man sprite sheet.

Mister Mike for the Bond Man sprite.

Warner Movie for edited Rockman 7FC Bass sprite.

Mega Man 8-bit Deathmatch and Megaman Maker projects for various sprites.

If I have forgotten anyone, please let me know and I will make sure they are credited here.
