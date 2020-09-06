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