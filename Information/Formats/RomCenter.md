# RomCenter Format

The [RomCenter](http://www.romcenter.com/) DAT format is not like most of the others since it is derived from standard INI files, but has a strict set of sections and possible name/value pairs. Similar to the [ClrMamePro format](https://github.com/SabreTools/SabreTools/wiki/ClrMamePro), it is meant to be easily created and edited manually but is more easily parsed (in theory) due to the standardized INI format that it follows. The only caveat is that individual file information lines use a special deliminating character (¬) that makes manual editing tricky unless you have that to hand.

The four different sections have similar usage to what can be found in all other DAT formats, with a special exception being DAT/plugin, which is unique to RomCenter. The CREDITS, DAT, and EMULATOR sections comprise of the header, which also includes the DAT/split and DAT/merge fields, which are the equivalent to `forcemerging split` and `forcemerging merge` in the other formats and are thus mutually exclusive.

Each individual game in the GAMES section are patterned off of the following format:

    ¬parent name¬parent description¬game name¬game description¬rom name¬rom crc¬rom size¬romof name¬merge name¬

## Example

Every part matches to something else that would be found in the other standardized formats. Note the usage of the special character to deliminate. Also note that every line has to contain a reference to the parent set name, so be careful when editing by hand. See below for a complete example of a sample DAT in this format. All information below is sourced from [http://www.logiqx.com/DatFAQs/RomCenter.php](http://www.logiqx.com/DatFAQs/RomCenter.php).

    [CREDITS]
    author=AUTHOR
    version=VERSION
    comment=COMMENT
    email=EMAIL (only in 2.50)
    homepage=HOMEPAGE (only in 2.50)
    url=URL (only in 2.50)
    date=DATE (only in 2.50)
    
    [DAT]
    version=1.92|2.00|2.50
    plugin=|arcade.dll
    split=0|1
    merge=0|1
    
    [EMULATOR]
    refname=DATNAME
    version=DESCRIPTION
    
    [GAMES]
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv0h.bin¬86bb8cb6¬1024¬invaders¬¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv02.bin¬0e159534¬1024¬invaders¬¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.g¬6bfaca4a¬2048¬invaders¬invaders.g¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.f¬0ccead96¬2048¬invaders¬invaders.f¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬tv04.m1¬cd2c67f6¬2048¬invaders¬¬
