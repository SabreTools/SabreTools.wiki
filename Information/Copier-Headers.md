# Copier Headers

The following systems have header skipper files that this program can work with, both in terms of rebuilding and verifying:

- Atari 7800
- Atari Lynx
- Commodore PSID Music
- NEC PC-Engine / TurboGrafx 16
- Nintendo 64
- Nintendo Famicom / Nintendo Entertainment System
- Nintendo Famicom Disk System
- Nintendo Super Famicom / Super Nintendo Entertainment System
- Nintendo Super Famicom / Super Nintendo Entertainment System SPC Music

Below is a brief description of each copier header and how they are detected (this section is a work in progress):

## Atari 7800

`a7800` or `a7800.xml`

### Description

Atari 7800 copier headers take up `0x80` bytes at the start of the file. See [a7800.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/a7800.xml) for more details.

## Atari Lynx

`lynx` or `lynx.xml`

### Description

Atari Lynx copier headers take up up `0x40` bytes at the start of the file. See [lynx.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/lynx.xml) for more details.

## Commodore PSID Music

`psid` or `psid.xml`

### Description

Commodore PSID music headers take up a variable amount of byte at the start of the file, either `0x76` or `0x7c` bytes. See [psid.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/psid.xml) for more details.

## NEC PC-Engine / TurboGrafx 16

`pce` or `pce.xml`

### Description

NEC PC-Engine / TurboGrafx 16 headers take up `0x200` bytes at the start of the file. See [pce.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/pce.xml) for more details.

## Nintendo 64

`n64` or `n64.xml`

### Description

Nintendo 64 does not have copier headers, rather the byte order is what can be different between files. See [n64.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/n64.xml) for more details.

## Nintendo Famicom / Nintendo Entertainment System

`nes` or `nes.xml`

### Description

Nintendo Famicom / Nintendo Entertainment System headers (commonly referred to as "iNES" headers due to the program that popularized them) take up `0x10` bytes at the start of the file. See [nes.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/nes.xml) for more details.

## Nintendo Famicom Disk System

`fds` or `fds.xml`

### Description

Nintendo Famicom Disk System headers take up `0x10` bytes at the start of the file. See [fds.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/fds.xml) for more details.

## Nintendo Super Famicom / Super Nintendo Entertainment System

`snes` or `snes.xml`

### Description

Nintendo Super Famicom / Super Nintendo Entertainment System headers take up `0x200` bytes at the start of the file. See [snes.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/snes.xml) for more details.

## Nintendo Super Famicom / Super Nintendo Entertainment System SPC Music

`spc` or `spc.xml`

### Description

Nintendo Super Famicom / Super Nintendo Entertainment System SPC Music headers take up `0x100` bytes at the start of the file. See [spc.xml](https://github.com/SabreTools/SabreTools/blob/main/SabreTools.Library/Skippers/spc.xml) for more details.