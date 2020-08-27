# Statistics Output

**Flags:** `-st, --stats`

This will output by default the combined statistics for all input DAT files.

The stats that are outputted are as follows:
- Total uncompressed size
- Number of games found
- Number of roms found
- Number of disks found
- Items that include a CRC
- Items that include a MD5
- Items that include a SHA-1
- Items that include a SHA-256
- Items that include a SHA-384
- Items that include a SHA-512
- Items with Nodump status

## Options

-srt=, --report-type=	   Output statistics to a specified format
		  Add outputting the created DAT to known format. Multiple instances of
		  this flag are allowed.
		  
		  Possible values are:
		  all			  - All available DAT types
		  csv			  - Standardized Comma-Separated Value
		  html			 - HTML webpage
		  ssv			  - Standardized Semicolon-Separated Value
		  text			 - Generic textfile
		  tsv			  - Standardized Tab-Separated Value

	  -as, --all-stats			Write all statistics to all available formats [DEPRECIATED]
		  Output all statistical information to all available formats.
		  [DEPRECIATED]

	  -csv, --csv				 Output in Comma-Separated Value format [DEPRECIATED]
		  Output all statistical information in standardized CSV format.
		  [DEPRECIATED]

	  -html, --html			   Output in HTML format [DEPRECIATED]
		  Output all statistical information in standardized HTML format.
		  [DEPRECIATED]

	  -tsv, --tsv				 Output in Tab-Separated Value format [DEPRECIATED]
		  Output all statistical information in standardized TSV format.
		  [DEPRECIATED]

	  -txt, --text				Output in generic text format [DEPRECIATED]
		  Output all statistical information in generic text format. If no
		  other format flags are enabled, this is the default output.
		  [DEPRECIATED]

	  -f=, --filename=			Set the external name of the DAT
		  Set the external filename for the output DAT(s)

	  -out=, --output-dir=		Output directory
		  This sets an output folder to be used when the files are created. If
		  a path is not defined, the runtime directory is used instead.

	  -bc, --baddump-column	   Add baddump stats to output
		  Add a new column or field for counting the number of baddumps in the
		  DAT.

	  -nc, --nodump-column		Add statistics for nodumps to output
		  Add a new column or field for counting the number of nodumps in the
		  DAT.

	  -ind, --individual		  Process input DATs individually
		  In cases where DATs would be processed in bulk, this flag allows them
		  to be processed on their own instead.

## Examples