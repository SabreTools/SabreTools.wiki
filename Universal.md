# Universal Features

These are features that generally are run standalone or act differently than the other feature flags.

## Help / Detailed Help

**Flags**: `-?, -h, --help` for simple help and `-??, -hd, --help-detailed` for detailed help

Shows the list of available features if no additional parameters are supplied. Shows a list of available feature flags if a feature name or flag is supplied.

## Script

**Flags**: `--script`

Enables "script execution mode". This ensures that the screen doesn't attempt to get cleared at the start or end of runs and produces a friendlier output for running inside of scripts.

## Common Feature Information

This section is for information that is common among one or more features or requires more explanation than should be included on a single feature page. Many of the pieces of information here are derived from the original help text for individual flags or from source code (and comments within the code).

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

For more information about how any of these are detected, see [Skipper source code](https://github.com/SabreTools/SabreTools/tree/main/SabreTools.Library/Skippers) and look at the `.xml` files.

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

## Enumerations and Values

This section is for (mostly) Field-related values that have a concrete list of possible inputs.

### Chip Types

Below is a list of chip types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `raster` | Machine uses raster graphics |
| `vector` | Machine uses vector graphics |
| `lcd` | Machine uses an LCD display |
| `svg` | Machine uses an SVG overlay |
| `unknown` | Display type is unknown |

### Display Types

Below is a list of display types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `cpu` | Represents a CPU chip on a machine |
| `audio` | Represents an audio processing chip on a machines |

### Endianness

Below is a list of endianness values and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `big` | Represents big-endian architecture |
| `little` | Represents little-endian architecture |

### Feature Statuses

Below is a list of feature statuses and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `unemulated` | This feature is considered entirely unemulated. |
| `imperfect` | This feature has issues with emulation. |

### Feature Types

Below is a list of feature types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `protection` | There is no information available at this time. |
| `palette` | There is no information available at this time. |
| `graphics` | There is no information available at this time. |
| `sound` | There is no information available at this time. |
| `controls` | There is no information available at this time. |
| `keyboard` | There is no information available at this time. |
| `mouse` | There is no information available at this time. |
| `microphone` | There is no information available at this time. |
| `camera` | There is no information available at this time. |
| `disk` | There is no information available at this time. |
| `printer` | There is no information available at this time. |
| `lan` | There is no information available at this time. |
| `wan` | There is no information available at this time. |
| `timing` | There is no information available at this time. |

If you have more information on any of the above values, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### Item Statuses

Below is a list of item statuses and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `good` | Item is considered to be a good dump of the original media |
| `baddump` | Item is considered to be a bad dump of the original media |
| `nodump` | Item has not been dumped (or properly dumped) from the original media |
| `verified` | Item is considered to be a good dump and verified against other dumps of the same media |

### Item Types

Below is a list of item types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `adjuster` | There is no information available at this time. |
| `analog` | There is no information available at this time. |
| `archive` | Archive name as a separate item |
| `biosset` | BIOS to be used with a machine |
| `blank` | Internal type used as a placeholder |
| `chip` | There is no information available at this time. |
| `condition` | There is no information available at this time. |
| `configuration` | There is no information available at this time. |
| `control` | Controller information for a machine, usually contains `input` items |
| `dataarea` | There is no information available at this time. |
| `device` | There is no information available at this time. |
| `device_ref` | Contains name of another set representing a device |
| `dipswitch` | There is no information available at this time. |
| `disk` | CHD file information |
| `diskarea` | There is no information available at this time. |
| `display` | Machine display information as a separate item |
| `driver` | There is no information available at this time. |
| `extension` | Extension value as a separate item for filtering |
| `feature` | There is no information available at this time. |
| `info` | There is no information available at this time. |
| `input` | Represents a single input for a machine |
| `instance` | There is no information available at this time. |
| `location` | There is no information available at this time. |
| `media` | Aaruformat file information |
| `part` | There is no information available at this time. |
| `partfeature` | There is no information available at this time. |
| `port` | There is no information available at this time. |
| `ramoption` | There is no information available at this time. |
| `release` | There is no information available at this time. |
| `rom` | Represents generic file information |
| `sample` | Reference to a specific (usually WAV-formatted) sample file |
| `setting` | There is no information available at this time. |
| `sharedfeat` | There is no information available at this time. |
| `slot` | Represents a single slot on a machine, such as a cartridge or controller slot |
| `slotoption` | Represents a single option for a given slot, contains name of another set representing the option |
| `softwarelist` | Name of a software list associated with the machine |
| `sound` | There is no information available at this time. |

If you have more information on any of the above types, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### Loadflags

Below is a list of loadflags and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `load16_byte` | There is no information available at this time. |
| `load16_word` | There is no information available at this time. |
| `load16_word_swap` | There is no information available at this time. |
| `load32_byte` | There is no information available at this time. |
| `load32_word` | There is no information available at this time. |
| `load32_word_swap` | There is no information available at this time. |
| `load32_dword` | There is no information available at this time. |
| `load64_word` | There is no information available at this time. |
| `load64_word_swap` | There is no information available at this time. |
| `reload` | There is no information available at this time. |
| `fill` | There is no information available at this time. |
| `continue` | There is no information available at this time. |
| `reload_plain` | There is no information available at this time. |
| `ignore` | There is no information available at this time. |

If you have more information on any of the above values, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### Machine Types

Below is a list of machine types and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `bios` | BIOS set, usually something like original hardware that other software ran on but is useless by itself |
| `device` | Device set, usually a peripheral or other "device" that could be attached to another machine |
| `mechanical` | Mechanical set, usually a machine with no screen or otherwise logic only. Sometimes applied to pinball machines |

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

If you have more information on any of the above values, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### openMSX Subtypes

Below is a list of openMSX subtypes and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `rom` | There is no information available at this time. |
| `megarom` | There is no information available at this time. |
| `sccpluscart` | There is no information available at this time. |

If you have more information on any of the above values, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### Packing Modes

Below is a list of packing modes and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `zip` | This mode instructs the program to rebuild all sets to named archives. |
| `unzip` | This mode instructs the program to rebuild all sets to named folders. |
| `partial` | This mode instructs the program to rebuild all sets that have more than one item to named folders, with the rest rebuilt to the output folder without named subfolders. |
| `flat` | This mode instructs the program to rebuild all sets to the output folder without named subfolders. |

Please note that both `partial` and `flat` are not common and may not be supported as header flags in all programs.

### Relations

Below is a list of relations and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `eq` | There is no information available at this time. |
| `ne` | There is no information available at this time. |
| `gt` | There is no information available at this time. |
| `le` | There is no information available at this time. |
| `lt` | There is no information available at this time. |
| `ge` | There is no information available at this time. |

If you have more information on any of the above values, please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls).

### SoftwareList Statuses

Below is a list of softwarelist statuses and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `original` | This software list represents original media for a machine. |
| `compatible` | This software list represents media that is compatible with the machine. |

### Support Statuses

Below is a list of support statuses and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `good` | Item is properly supported. |
| `imperfect` | Item is partially supported. |
| `preliminary` | Item either has no support or a skeleton. |

### Supported

Below is a list of supported values and a brief description of each:

| Value | Description |
| ----- | ----------- |
| `no` | Machine is not supported currently. |
| `partial` | Machine is in partially runnable state. |
| `yes` | Machine should be fully supported. |