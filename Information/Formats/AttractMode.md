# AttractMode Format

[AttractMode](http://attractmode.org/) is an emulator frontend that allows an end user to set up multiple emulators for easy access. For some reason, AttractMode has its own DAT format that is SSV-derived. Here is the current list of fields in the order that they are parsed:

| Value | Notes |
| --- | --- |
| #Name / #Romname | |
| Title | |
| Emulator | |
| CloneOf | |
| Year | |
| Manufacturer | |
| Category | |
| Players | |
| Rotation | |
| Control | |
| Status | |
| DisplayCount | |
| DisplayType | |
| AltRomname | |
| AltTitle | |
| Extra | |
| Buttons | |
| Favorite | Only included if first field is called "#Romname" |
| Tags | Only included if first field is called "#Romname" |
| PlayedCount | Only included if first field is called "#Romname" |
| PlayedTime | Only included if first field is called "#Romname" |
| FileIsAvailable | Only included if first field is called "#Romname" |

All of these are the column names that should be the first line of the DAT, which takes one of two forms:

    #Name;Title;Emulator;CloneOf;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons

or

    #Romname;Title;Emulator;Cloneof;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons;Favourite;Tags;PlayedCount;PlayedTime;FileIsAvailable

## Example

Here is a manfuactured example of an AttractMode file to briefly demonstrate the layout. Please note that it uses the "short" header version from above and does not include all fields. Empty fields are just denoted by two `;` being next to one another.

    #Name;Title;Emulator;CloneOf;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons
    machineb;abc.bin;MAME;machinea;19xx;Game Maker;Arcade;4;0;4-button;good;1;raster;;;;6
