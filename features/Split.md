# Specialized DAT Splitting

**Flags:** `-sp, --split`

This feature allows the user to split input DATs by a number of different possible criteria. See the individual input information for details. More than one split type is allowed at a time.

## Options

	  -ot=, --output-type=		Output DATs to a specified format
		  Add outputting the created DAT to known format. Multiple instances of
		  this flag are allowed.
		  
		  Possible values are:
		  all				- All available DAT types
		  am, attractmode	- AttractMode XML
		  cmp, clrmamepro	- ClrMamePro
		  csv				- Standardized Comma-Separated Value
		  dc, doscenter		- DOSCenter
		  json				- JSON
		  lr, listrom		- MAME Listrom
		  lx, listxml		- MAME Listxml
		  miss, missfile	- GoodTools Missfile
		  md5				- MD5
		  msx, openmsx		- openMSX Software List
		  ol, offlinelist	- OfflineList XML
		  rc, romcenter		- RomCenter
		  ripemd160			- RIPEMD160 (.NET Framework 4.8 only)
		  sd, sabredat		- SabreDat XML
		  sfv				- SFV
		  sha1				- SHA1
		  sha256			- SHA256
		  sha384			- SHA384
		  sha512			- SHA512
		  smdb, everdrive	- Everdrive SMDB
		  sl, softwarelist	- MAME Software List XML
		  ssv				- Standardized Semicolon-Separated Value
		  tsv				- Standardized Tab-Separated Value
		  xml, logiqx		- Logiqx XML

		  -dpc, --deprecated		 Output 'game' instead of 'machine'
			  By default, Logiqx XML DATs output with the more modern "machine"
			  tag for each set. This flag allows users to output the older
			  "game" tag instead, for compatibility reasons. [Logiqx only]

	  -out=, --output-dir=		Output directory
		  This sets an output folder to be used when the files are created. If
		  a path is not defined, the runtime directory is used instead.

	  -ip, --inplace			  Write to the input directories, where possible
		  By default, files are written to the runtime directory (or the output
		  directory, if set). This flag enables users to write out to the
		  directory that the DATs originated from.

	  -es, --extension			Split DAT(s) by two file extensions
		  For a DAT, or set of DATs, allow for splitting based on a list of
		  input extensions. This can allow for combined DAT files, such as
		  those combining two separate systems, to be split. Files with any
		  extensions not listed in the input lists will be included in both
		  outputted DAT files.

		  -exta=, --exta=			 Set extension to be included in first DAT
			  Set the extension to be used to populate the first DAT. Multiple
			  instances of this flag are allowed.

		  -extb=, --extb=			 Set extension to be included in second DAT
			  Set the extension to be used to populate the second DAT. Multiple
			  instances of this flag are allowed.

	  -hs, --hash				 Split DAT(s) or folder by best-available hashes
		  For a DAT, or set of DATs, allow for splitting based on the best
		  available hash for each file within. The order of preference for the
		  outputted DATs is as follows: Nodump, SHA-512, SHA-384, SHA-256,
		  SHA-1, MD5, CRC (or worse).

	  -ls, --level				Split a SuperDAT or folder by lowest available level
		  For a DAT, or set of DATs, allow for splitting based on the lowest
		  available level of game name. That is, if a game name is
		  top/mid/last, then it will create an output DAT for the parent
		  directory "mid" in a folder called "top" with a game called "last".

		  -s, --short				 Use short output names
			  Instead of using ClrMamePro-style long names for DATs, use just
			  the name of the folder as the name of the DAT. This can be used
			  in conjunction with --base to output in the format of "Original
			  Name (Name)" instead.

		  -ba, --base				 Use source DAT as base name for outputs
			  If splitting an entire folder of DATs, some output files may be
			  normally overwritten since the names would be the same. With this
			  flag, the original DAT name is used in the output name, in the
			  format of "Original Name(Dir - Name)". This can be used in
			  conjunction with --short to output in the format of "Original
			  Name (Name)" instead.

	  -szs, --size				Split DAT(s) or folder by file sizes
		  For a DAT, or set of DATs, allow for splitting based on the sizes of
		  the files, specifically if the type is a Rom (most item types don't
		  have sizes).

		  -rad=, --radix=			 Set the midpoint to split at
			  Set the size at which all roms less than the size are put in the
			  first DAT, and everything greater than or equal goes in the
			  second.

	  -ts, --type				 Split DAT(s) or folder by file types (rom/disk)
		  For a DAT, or set of DATs, allow for splitting based on the types of
		  the files, specifically if the type is a rom or a disk.

## Examples