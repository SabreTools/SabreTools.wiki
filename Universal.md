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