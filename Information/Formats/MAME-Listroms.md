# MAME Listroms Format

In more recent builds of [MAME](http://mamedev.org/), it is possible to run the command `mame.exe -listroms` and have it output a human-readable format that shows what files are needed for a given game. This tends to be the only way that this type of file is generated and for good reason: it is probably the worst type of file to parse for a program even though it is well-structured. The only things included in this are the file names, their CRC and SHA-1 (if available) followed by some basic text for bad and missing dumps.

One final note: As far as I am aware, SabreTools is the only program that can read from and convert to this DAT format. Not that many users will be taking advantage of this.

## Example

For the sake of being complete, here is an example of a properly created MAME Listroms file. Note the complete absence of a header.

    ROMs required for driver "GAMEWITHROMS".
    Name                                   Size Checksum
    goodfile.1                             2048 CRC(8e68533e) SHA1(a257c556d31691068ed5c991f1fb2b51da4826db)
    badfile.u34                              32 BAD CRC(1d298cb0) SHA1(bb0bb62365402543e3154b9a77be9c75010e6abc) BAD_DUMP
    whererufile.h1                          279 NO GOOD DUMP KNOWN

    ROMs required for driver "GAMEWITHCHDS".
    Name                                   Size Checksum
    legitdisk                                   SHA1(0123456789012345678901234567890123456789)
    notsolegitdisk                              BAD SHA1(da39a3ee5e6b4b0d3255bfef95601890afd80709) BAD_DUMP
    missingdisk                                 NO GOOD DUMP KNOWN

    No ROMs required for device "INTERNALDEVICE".
