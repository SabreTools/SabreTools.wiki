# DAT From Dir (DFD/D2D)

**Flags:** `-d, --d2d, --dfd`

Create a DAT file from an input directory or set of files. By default, this will output a DAT named based on the input directory and the current date. It will also treat all archives as possible games and add all three hashes (CRC, MD5, SHA-1) for each file.

## Options

	  -nm, --skip-md5			 Don't include MD5 in output
		  This allows the user to skip calculating the MD5 for each of the
		  files which will speed up the creation of the DAT.

	  -nr160, --skip-ripemd160	Don't include RIPEMD160 in output
		  This allows the user to skip calculating the RIPEMD160 for each of
		  the files which will speed up the creation of the DAT.
		  .NET Framework 4.8 only.

	  -ns, --skip-sha1			Don't include SHA-1 in output
		  This allows the user to skip calculating the SHA-1 for each of the
		  files which will speed up the creation of the DAT.

	  -ns256, --skip-sha256	   Include SHA-256 in output
		  This allows the user to skip calculating the SHA-256 for each of the
		  files which will speed up the creation of the DAT.

	  -ns384, --skip-sha384	   Include SHA-384 in output
		  This allows the user to skip calculating the SHA-384 for each of the
		  files which will speed up the creation of the DAT.

	  -ns512, --skip-sha512	   Include SHA-512 in output
		  This allows the user to skip calculating the SHA-512 for each of the
		  files which will speed up the creation of the DAT.

	  --nss, --skip-spamsum	   Include SpamSum in output
		  This allows the user to skip calculating the SpamSum for each of the
		  files which will speed up the creation of the DAT.

	  -b, --no-automatic-date	 Don't include date in file name
		  Normally, the DAT will be created with the date in the file name in
		  brackets. This flag removes that instead of the default.

	  -caf, --aaruformats-as-files		Treat AaruFormats as regular files
		  Normally, AaruFormats would be processed using their internal hash to
		  compare against the input DATs. This flag forces all AaruFormats to be
		  treated like regular files.

	  -aaf, --archives-as-files   Treat archives as files
		  Instead of trying to enumerate the files within archives, treat the
		  archives as files themselves. This is good for uncompressed sets that
		  include archives that should be read as-is.

	  -ic, --chds-as-files		Treat CHDs as regular files
		  Normally, CHDs would be processed using their internal hash to
		  compare against the input DATs. This flag forces all CHDs to be
		  treated like regular files.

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
		  ripemd160         - RIPEMD160 (.NET Framework 4.8 only)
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

	  -ro, --romba				Treat like a Romba depot (requires SHA-1)
		  This flag allows reading and writing of DATs and output files to and
		  from a Romba-style depot. This also implies TorrentGZ input and
		  output for physical files. Where appropriate, Romba depot files will
		  be created as well.

		--depr, --romba-depth		Set depth of depot for outputs
			Optionally, set the depth of output depots. Defaults to 4 deep
			otherwise.

	  -ska, --skip-archives	   Skip all archives
		  Skip any files that are treated like archives

	  -skf, --skip-files		  Skip all non-archives
		  Skip any files that are not treated like archives

	  -f=, --filename=			Set the external name of the DAT
		  Set the external filename for the output DAT(s)

	  -n=, --name=				Set the internal name of the DAT
		  Set the name header field for the output DAT(s)

	  -de=, --description=		Set the description of the DAT
		  Set the description header field for the output DAT(s)

	  -c=, --category=			Set the category of the DAT
		  Set the category header field for the output DAT(s)

	  -r=, --root=				Set a new rootdir
		  Set the rootdir (as used by SuperDAT mode) for the output DAT(s).

	  -v=, --version=			 Set the version of the DAT
		  Set the version header field for the output DAT(s)

	  -au=, --author=			 Set the author of the DAT
		  Set the author header field for the output DAT(s)

	  -em=, --email=			  Set a new email of the DAT
		  Set the email header field for the output DAT(s)

	  -hp=, --homepage=		   Set a new homepage of the DAT
		  Set the homepage header field for the output DAT(s)

	  -u=, --url=				 Set a new URL of the DAT
		  Set the URL header field for the output DAT(s)

	  -co=, --comment=			Set a new comment of the DAT
		  Set the comment header field for the output DAT(s)

	  -sd, --superdat			 Enable SuperDAT creation
		  Set the type flag to "SuperDAT" for the output DAT as well as
		  preserving the directory structure of the inputted folder, if
		  applicable.

	  -fm=, --forcemerging=	   Set force merging
		  Set the forcemerging tag to the given value.
		  Possible values are: None, Split, Device, Merged, Nonmerged, Full

	  -fn=, --forcenodump=		Set force nodump
		  Set the forcenodump tag to the given value.
		  Possible values are: None, Obsolete, Required, Ignore

	  -fp=, --forcepacking=	   Set force packing
		  Set the forcepacking tag to the given value.
		  Possible values are: None, Zip, Unzip, Partial, Flat

	  -ef=, --exclude-field=	  Exclude a game/rom field from outputs
		  Exclude any valid item or machine field from outputs. Examples
		  include: romof, publisher, and offset.

	  -1g1r, --one-game-per-region   Try to ensure one game per region
		  This allows users to input a list of regions to use to filter on
		  in order so only one game from each set of parent and clones will be
		  included. This requires either cloneof or romof tags to function
		  properly.

  		  -reg, --region		 Add a region for 1G1R
			  Add a region (in order) for use with 1G1R filtering. If this is
			  not supplied, then by default, only parent sets will be included
			  in the output. Multiple instances of this flag are allowed.

	  -orpg, --one-rom-per-game   Try to ensure each rom has its own game
		  In some cases, it is beneficial to have every rom put into its own
		  output set as a subfolder of the original parent. This flag enables
		  outputting each rom to its own game for this purpose.

	  -sds, --scene-date-strip	Remove date from scene-named sets
		  If this flag is enabled, sets with "scene" names will have the date
		  removed from the beginning. For example "01.01.01-Game_Name-GROUP"
		  would become "Game_Name-Group".

	  -ab, --add-blank-files	  Output blank files for folders
		  If this flag is set, then blank entries will be created for each of
		  the empty directories in the source. This is useful for tools that
		  require all folders be accounted for in the output DAT.

	  -ad, --add-date			 Add dates to items, where posible
		  If this flag is set, then the Date will be appended to each file
		  information in the output DAT. The output format is standardized as
		  "yyyy/MM/dd HH:mm:ss".

	  -cf, --copy-files		   Copy files to the temp directory before parsing
		  If this flag is set, then all files that are going to be parsed are
		  moved to the temporary directory before being hashed. This can be
		  helpful in cases where the temp folder is located on an SSD and the
		  user wants to take advantage of this.

	  -h=, --header=			  Set a header skipper to use, blank means all
		  Set the header special field for the output DAT(s). In file
		  rebuilding, this flag allows for either all copier headers (using string.Empty)
		  or specific copier headers by name (such as "fds.xml") to determine
		  if a file matches or not.

	  -ini=, --extra-ini=       Apply a MAME INI for given field(s)
		  Apply any valid MAME INI for any valid field in the DatFile. Inputs are
		  of the form 'Field:path\to\ini'. Multiple instances of this flag are
		  allowed.

	  -fi=, --filter=             Filter a game/rom field with the given value(s)
		  Filter any valid item or machine field from inputs. Filters are input
		  in the form 'key:value' or '!key:value', where the '!' signifies 'not'
		  matching. Numeric values may also prefix the 'value' with '>', '<', or
		  '=' accordingly. Key examples include: romof, category, and game.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -cat=, --category-filter=		  Filter by category
		  Include only items with this category in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -ncat=, --not-category=	 Filter by not category
		  Include only items without this category in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -gn=, --game-name=		  Filter by game name
		  Include only items with this game name in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -ngn=, --not-game-name=	 Filter by not game name
		  Include only items without this game name in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -gd=, --game-description=   Filter by game description
		  Include only items with this game description in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -ngd=, --not-game-description= Filter by not game description
		  Include only items without this game description in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -ofg, --match-of-tags	   Allow cloneof and romof tags to match game name filters
		  If filter or exclude by game name is used, this flag will allow those
		  filters to be checked against the romof and cloneof tags as well.
		  This can allow for more advanced set-building, especially in
		  arcade-based sets.

	  -rn=, --item-name=		  Filter by item name
		  Include only items with this item name in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -nrn=, --not-item-name=	 Filter by not item name
		  Include only items without this item name in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -rt=, --item-type=		  Filter by item type
		  Include only items with this item type in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -nrt=, --not-item-type=	 Filter by not item type
		  Include only items without this item type in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -sgt=, --greater=		   Filter by size >=
		  Only include items whose size is greater than or equal to this value
		  in the output DAT. Users can specify either a regular integer number
		  or a number with a standard postfix. e.g. 8kb => 8000 or 8kib => 8192

	  -slt=, --less=			  Filter by size =<
		  Only include items whose size is less than or equal to this value in
		  the output DAT. Users can specify either a regular integer number or
		  a number with a standard postfix. e.g. 8kb => 8000 or 8kib => 8192

	  -seq=, --equal=			 Filter by size ==
		  Only include items of this exact size in the output DAT. Users can
		  specify either a regular integer number or a number with a standard
		  postfix. e.g. 8kb => 8000 or 8kib => 8192

	  -crc=, --crc=			   Filter by CRC hash
		  Include only items with this CRC hash in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -ncrc=, --not-crc=		  Filter by not CRC hash
		  Include only items without this CRC hash in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -md5=, --md5=			   Filter by MD5 hash
		  Include only items with this MD5 hash in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -nmd5=, --not-md5=		  Filter by not MD5 hash
		  Include only items without this MD5 hash in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -ripemd160=, --ripemd160=	  Filter by RIPEMD160 hash
		  Include only items with this RIPEMD160 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed. .NET Framework 4.8 only.

	  -nripemd160=, --not-ripemd160=	Filter by not RIPEMD160 hash
		  Include only items without this RIPEMD160 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed. .NET Framework 4.8 only

	  -sha1=, --sha1=			 Filter by SHA-1 hash
		  Include only items with this SHA-1 hash in the output. Additionally,
		  the user can specify an exact match or full C#-style regex for
		  pattern matching. Multiple instances of this flag are allowed.

	  -nsha1=, --not-sha1=		Filter by not SHA-1 hash
		  Include only items without this SHA-1 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -sha256=, --sha256=		 Filter by SHA-256 hash
		  Include only items with this SHA-256 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -nsha256=, --not-sha256=	Filter by not SHA-256 hash
		  Include only items without this SHA-256 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -sha384=, --sha384=		 Filter by SHA-384 hash
		  Include only items with this SHA-384 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -nsha384=, --not-sha384=	Filter by not SHA-384 hash
		  Include only items without this SHA-384 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -sha512=, --sha512=		 Filter by SHA-512 hash
		  Include only items with this SHA-512 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -nsha512=, --not-sha512=	Filter by not SHA-512 hash
		  Include only items without this SHA-512 hash in the output.
		  Additionally, the user can specify an exact match or full C#-style
		  regex for pattern matching. Multiple instances of this flag are
		  allowed.

	  -is=, --status=			 Include only items with a given status
		  Include only items with this item status in the output. Multiple
		  instances of this flag are allowed.
		  Possible values are: None, Good, BadDump, Nodump, Verified

	  -nis=, --not-status=		Exclude only items with a given status
		  Include only items without this item status in the output. Multiple
		  instances of this flag are allowed.
		  Possible values are: None, Good, BadDump, Nodump, Verified

	  -gt=, --game-type=		  Include only games with a given type
		  Include only items with this game type in the output. Multiple
		  instances of this flag are allowed.
		  Possible values are: None, Bios, Device, Mechanical

	  -ngt=, --not-game-type=	 Exclude only games with a given type
		  Include only items without this game type in the output. Multiple
		  instances of this flag are allowed.
		  Possible values are: None, Bios, Device, Mechanical

	  -run, --runnable			Include only items that are marked runnable
		  This allows users to include only verified runnable games.

	  -nrun, --not-runnable	   Include only items that are not marked runnable
		  This allows users to include only unrunnable games.

	  -t=, --temp=				Set the temporary directory to use
		  Optionally, a temp folder can be supplied in the case the default
		  temp directory is not preferred.

	  -out=, --output-dir=		Output directory
		  This sets an output folder to be used when the files are created. If
		  a path is not defined, the runtime directory is used instead.

	  -mt=, --threads=			Amount of threads to use (default = # cores)
		  Optionally, set the number of threads to use for the multithreaded
		  operations. The default is the number of available machine threads;
		  -1 means unlimited threads created.

## Examples

Create an XML DAT from a folder of zipped sets setting a custom name

	--dfd --output-type=xml --name=DatName Path\To\Files