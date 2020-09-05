# Universal Features

These are features that generally are run standalone or act differently than the other feature flags.

## Help / Detailed Help

**Flags**: `-?, -h, --help` for simple help and `-??, -hd, --help-detailed` for detailed help

Shows the list of available features if no additional parameters are supplied. Shows a list of available feature flags if a feature name or flag is supplied.

## Script

**Flags**: `--script`

Enables "script execution mode". This ensures that the screen doesn't attempt to get cleared at the start or end of runs and produces a friendlier output for running inside of scripts.

## Notes

### Copier Headers

The following systems have headers that this program can work with:

- Atari 7800
- Atari Lynx
- Commodore PSID Music
- NEC PC - Engine / TurboGrafx 16
- Nintendo Famicom / Nintendo Entertainment System
- Nintendo Famicom Disk System
- Nintendo Super Famicom / Super Nintendo Entertainment System
- Nintendo Super Famicom / Super Nintendo Entertainment System SPC

### DatFile Formats

Below is a list of possible DatFile output types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `all` | All available DatFile types |
| `am, attractmode` | [AttractMode](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#attractmode-format) |
| `cmp, clrmamepro` | [ClrMamePro](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#clrmamepro-format) |
| `csv` | [Standardized CSV](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#standardized-csv-and-tsv-formats) |
| `dc, doscenter` | [DOSCenter](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#doscenter-format) |
| `everdrive, smdb` | [Everdrive SMDB](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#everdrive-smdb-format) |
| `json` | [Standardized JSON](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#standardized-json-format) |
| `lr, listrom` | [MAME Listrom](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#mame-listroms-format) |
| `lx, listxml` | [MAME ListXML](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#mame-list-xml-format) |
| `md5` | [MD5 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `miss, missfile` | [Missfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#missfile-format) |
| `msx, openmsx` | [openMSX](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#openmsx-xml-format) |
| `ol, offlinelist` | [OfflineList](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#offlinelist-xml-format) |
| `rc, romcenter` | [RomCenter](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#romcenter-format) |
| `ripemd160` | [RIPEMD160 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) (Only available in .NET Framework 4.8 builds) |
| `sd, sabredat` | [SabreDAT](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sabredat-format) |
| `sfv` | [SFV Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `sha1` | [SHA-1 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `sha256` | [SHA-256 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `sha384` | [SHA-384 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `sha512` | [SHA-512 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `sl, softwarelist` | [SoftwareList](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#mame-software-list-xml-format) |
| `spamsum` | [SpamSum Hashfile](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#sfv-hashing-formats) |
| `ssv` | [Standardized SSV](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#standardized-csv-and-tsv-formats) |
| `tsv` | [Standardized TSV](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#standardized-csv-and-tsv-formats) |
| `xml, logiqx` | [Logiqx](https://github.com/SabreTools/SabreTools/wiki/DAT-File-Formats#logiqx-xml-format) |

More formats may be supported in the future if they contain hash information. Please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls) to add more support.

### Fields

For any command that includes a `field` of any sort, the name of the fields are standardized:
- If the field is in the header (such as filename, author, date), the format will be `header.name`
- If the field is in the game/machine (such as game name, publisher, manufacturer), the format will be `game.name`
- If the field is in the dat items (such as CRC, size, or optional flag), the format will be `item.name`

**Below WILL BE a list of all currently available fields**

### Merging Modes

Below is a list of merging modes and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `split` | Split means that child sets (those that contain `romof` and `cloneof` tags) are processed so that they have all items that are in the parent `romof` and `cloneof` sets removed. This reduces the size of any individual set. |
| `merged` | Merged means that child sets (those that contain `romof` and `cloneof` tags) are processed so that they are included as subfolders of the parent `cloneof` set. This reduces the number of individual sets that are in the output folder. This also removes any items that are marked as merged between the parent and child. |
| `nonmerged` | Nonmerged means that child sets (those that contain `romof` and `cloneof` tags) are processed so that they have all items from the parent `cloneof` and `romof` sets. This makes it so that each individual set is more likely to be self-contained. This also removes any items that are marked as merged between the parent and child. |
| `full` | Fully nonmerged is similar to `nonmerged` but also includes items from device references and slot options, if available. This makes it so that each individual set is fully self-contained, including optional addons. This also removes any items that are marked as merged between the parent and child. |
| `device` | Device nonmerged is a hybrid mode that **only** includes items from device references and slot options but not `cloneof` or `romof` parents. This is most useful for reducing the amount of individual sets while maintaining something that resembles a `split` setup. |

Please note that both `full` and `device` are not common and may not be supported as header flags in all programs.

### Nodump Modes

Below is a list of nodump modes and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `obsolete` | There is no information available at this time. |
| `required` | There is no information available at this time. |
| `ignore` | There is no information available at this time. |

### Packing Modes

Below is a list of packing modes and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `zip` | This mode instructs the program to rebuild all sets to named archives. |
| `unzip` | This mode instructs the program to rebuild all sets to named folders. |
| `partial` | This mode instructs the program to rebuild all sets that have more than one item to named folders, with the rest rebuilt to the output folder without named subfolders. |
| `flat` | This mode instructs the program to rebuild all sets to the output folder without named subfolders. |

Please note that both `partial` and `flat` are not common and may not be supported as header flags in all programs.

### Prefix and Postfix Replacement Strings

 Below is a list of strings that can be used to act as placeholders for prefix and postfix additions. If the field in question does not exist, it will replace it with an empty string instead:

| Value | Description |
| ----- | ----------- |
| `%game%, %machine%` | Replaced with the game/machine name |
| `%name%` | Replaced with the item name |
| `%manufacturer%` | Replaced with game/machine manufacturer |
| `%publisher%` | Replaced with game/machine publisher |
| `%category%` | Replaced with game/machine category |
| `%crc%` | Replaced with item CRC32 hash |
| `%md5%` | Replaced with item MD5 hash |
| `%ripemd160%` | Replaced with item RIPEMD160 hash (Only available in .NET Framework 4.8 builds) |
| `%sha1%` | Replaced with item SHA-1 hash |
| `%sha256%` | Replaced with item SHA-256 hash |
| `%sha384%` | Replaced with item SHA-384 hash |
| `%sha512%` | Replaced with item SHA-512 hash |
| `%size%` | Replaced with item size |
| `%spamsum%` | Replaced with item SpamSum fuzzy hash |

More fields may be supported in the future. Please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls) to add them.

### Statistics Report Formats

Below are the list of possible Statistics output types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `all` | All available report types |
| `csv` | Standardized Comma-Separated Value |
| `html` | HTML webpage |
| `ssv` | Standardized Semicolon-Separated Value |
| `text` | Generic textfile |
| `tsv` | Standardized Tab-Separated Value |