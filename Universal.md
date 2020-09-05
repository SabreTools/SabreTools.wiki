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

### Fields

For any command that includes a `field` of any sort, the name of the fields are standardized:
- If the field is in the header (such as filename, author, date), the format will be `header.name`
- If the field is in the game/machine (such as game name, publisher, manufacturer), the format will be `game.name`
- If the field is in the dat items (such as CRC, size, or optional flag), the format will be `item.name`

**Below WILL BE a list of all currently available fields**

### Statistics Report Formats

Below are the list of possible Statistics output types:

| Value | Description |
| ----- | ----------- |
| `all` | All available report types |
| `csv` | Standardized Comma-Separated Value |
| `html` | HTML webpage |
| `ssv` | Standardized Semicolon-Separated Value |
| `text` | Generic textfile |
| `tsv` | Standardized Tab-Separated Value |