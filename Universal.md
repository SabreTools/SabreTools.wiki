# Universal Features

These are features that generally are run standalone or act differently than the other feature flags.

## Help / Detailed Help

**Flags**: `-?, -h, --help` for simple help and `-??, -hd, --help-detailed` for detailed help

Shows the list of available features if no additional parameters are supplied. Shows a list of available feature flags if a feature name or flag is supplied.

## Script

**Flags**: `--script`

Enables "script execution mode". This ensures that the screen doesn't attempt to get cleared at the start or end of runs and produces a friendlier output for running inside of scripts.

## Common Feature Information

This section is for information that is common among one or more features or requires more explanation than should be included on a single feature page. Many of the pieces of information here are derived from the original help text for individual flags or from codes (or comments within the code). This section is a work in progress.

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
- If the field is in the game/machine (such as game name, publisher, manufacturer), the format will be `game.name` or `machine.name`
- If the field is in the dat items (such as CRC, size, or optional flag), the format will be `item.name`

Below is a full list of currently supported header fields. Please note that not all header fields are currently accounted for, especially for OfflineList. This is a known issue and is actively being worked on.

| Value | Description | Type | Applies To |
| ----- | ----------- | ---- | ---------- |
| `header.filename` | External DatFile filename | `string` | Common DatFile header |
| `header.datname` | Internal DatFile name | `string` | Common DatFile header |
| `header.description` | DatFile description | `string` | Common DatFile header |
| `header.rootdir` | DatFile root directory | `string` | Common DatFile header (SuperDAT only) |
| `header.category` | DatFile category | `string` | Common DatFile header |
| `header.version` | DatFile version | `string` | Common DatFile header |
| `header.date` | DatFile date | `string` | Common DatFile header |
| `header.author` | DatFile author | `string` | Common DatFile header |
| `header.email` | DatFile email | `string` | Common DatFile header |
| `header.homepage` | DatFile homepage | `string` | Common DatFile header |
| `header.url` | DatFile URL | `string` | Common DatFile header |
| `header.comment` | DatFile comment | `string` | Common DatFile header |
| `header.skipper` | Header skipper | `string` | Common DatFile header |
| `header.type` | DatFile type field | `string` | Common DatFile header (SuperDAT only) |
| `header.forcemerging` | Force merging | `enum` | Common DatFile header, see [Merging Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#merging-modes) for more details about supported values. |
| `header.forcenodump` | Force nodump | `enum` | Common DatFile header, see [Nodump Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#nodump-modes) for more details about supported values. |
| `header.forcepacking` | Force packing | `enum` | Common DatFile header, see [Packing Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#packing-modes) for more details about supported values. |
| `header.debug` | Debug status | `bool?` | ListXML and Logiqx only |
| `header.mameconfig` | MAME configuration name | `string` | ListXML only |
| `header.build` | Build version | `string` | Logiqx only |
| `header.system` or `header.plugin` | System or plugin name | `string` | Logiqx, OfflineList, and RomCenter only |
| `header.rommode` | Rom handling mode | `enum` | Logiqx only, see [Merging Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#merging-modes) for more details about supported values. |
| `header.biosmode` | BIOS handling mode | `enum` | Logiqx only, see [Merging Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#merging-modes) for more details about supported values. |
| `header.samplemode` | Sample handling mode | `enum` | Logiqx only, see [Merging Modes](https://github.com/SabreTools/SabreTools/wiki/Universal#merging-modes) for more details about supported values. |
| `header.lockrommode` | Lock Rom handling mode | `bool?` | Logiqx only |
| `header.lockbiosmode` | Lock BIOS handling mode | `bool?` | Logiqx only |
| `header.locksamplemode` | Lock Sample handling mode | `bool?` | Logiqx only |
| `header.screenshotswidth` | Screenshots width | `string` (should be numeric) | OfflineList only |
| `header.screenshotsheight` | Screenshots height | `string` (should be numeric) | OfflineList only |
| `header.info.name` | Infos list item name | `string` | OfflineList only |
| `header.info.visible` | Infos list item visiblity | `bool?` | OfflineList only |
| `header.info.inNamingOption` | Infos list item naming option flag | `bool?` | OfflineList only |
| `header.info.default` | Infos list item default status | `bool?` | OfflineList only |
| `header.canopen` | List of extensions that can be opened | `string` | OfflineList only |
| `header.romtitle` | Rom title pattern | `string` | OfflineList only |
| `header.rcversion` | RomCenter format version | `string` (should be numeric) | RomCenter only |

Below is a full list of currently supported game/machine fields. Please note that even though the examples below all use `machine` as the prefix, `game` is accepted as well:

| Value | Description | Type | Applies To |
| ----- | ----------- | ---- | ---------- |
| `machine.name` | Machine name | `string` | Common Machine field |
| `machine.comment` or `machine.extra` | Machine comment | `string` | Common Machine field |
| `machine.description` | Machine description | `string` | Common Machine field |
| `machine.year` | Machine year | `string` | Common Machine field |
| `machine.manufacturer` | Machine manufacturer | `string` | Common Machine field |
| `machine.publisher` | Machine publisher | `string` | Common Machine field |
| `machine.category` | Machine category | `string` | Common Machine field |
| `machine.romof` | Machine romof parent | `string` | Common Machine field |
| `machine.cloneof` | Machine cloneof parent | `string` | Common Machine field |
| `machine.sampleof` | Machine sampleof parent | `string` | Common Machine field |
| `machine.type` | Machine type | `enum` | Common Machine field, see [Machine Types](https://github.com/SabreTools/SabreTools/wiki/Universal#machine-types) for more details about supported values. |
| `machine.players` | Player count | `string` (might be numeric?) | AttractMode and Logiqx TruRip extension only |
| `machine.rotation` | Display rotation | `string` (might be numeric?) | AttractMode only |
| `machine.control` | Control method | `string` (might be enum?) | AttractMode only |
| `machine.amstatus` | AttractMode status flag | `string` (might be enum?) | AttractMode only |
| `machine.displaycount` | MDisplay count | `string` (might be numeric?) | AttractMode only |
| `machine.displaytype` | Display type | `string` (might be enum?) | AttractMode only |
| `machine.buttons` | Button count | `string` (might be numeric?) | AttractMode only |
| `machine.sourcefile` | Source file | `string` | ListXML and Logiqx only |
| `machine.runnable` | Runnability | `bool?` | ListXML and Logiqx only |
| `machine.board` | Board name | `string` | Logiqx only |
| `machine.rebuildto` | Machine rebuild location | `string` | Logiqx only |
| `machine.titleid` | Title ID | `string` | Logiqx TruRip extension only |
| `machine.developer` | Developer | `string` | Logiqx TruRip extension only |
| `machine.genre` | Primary game genre | `string` (might be enum?) | Logiqx TruRip extension only |
| `machine.subgenre` | Secondary game genre | `string` (might be enum?) | Logiqx TruRip extension only |
| `machine.ratings` | Game rating | `string` (might be numeric?) | Logiqx TruRip extension only |
| `machine.score` | Game score | `string` (might be numeric?) | Logiqx TruRip extension only |
| `machine.enabled` | Enabled status | `string` (might be bool?) | Logiqx TruRip extension only |
| `machine.crc` | CRC status(?) | `string` (might be bool?) | Logiqx TruRip extension only |
| `machine.relatedto` | Related game name | `string` | Logiqx TruRip extension only |
| `machine.genmsxid` | Generation MSX game ID | `string` (might be numeric?) | openMSX only |
| `machine.system` | MSX system the game is for | `string` (might be enum?) | openMSX only |
| `machine.country` | Country of origin | `string` | openMSX only |
| `machine.supported` | Support status | `enum` | SoftwareList only, see [Supported](https://github.com/SabreTools/SabreTools/wiki/Universal#supported) for more details about supported values. |

Below is a full list of currently supported item fields:

| Value | Description | Type | Applies To |
| ----- | ----------- | ---- | ---------- |
| `item.type` | Item type | `enum` | Common DatItem field, see [Item Types](https://github.com/SabreTools/SabreTools/wiki/Universal#item-types) for more details about supported values. |
| `item.name` | Name | `string` | `adjuster`, `archive`, `biosset`, `chip`, `configuration`, `device_ref`, `dipswitch`, `disk`, `info`, `media`, `ramoption`, `release`, `rom`, `sample`, `sharedfeat`, `slot`, and `softwarelist` only |
| `item.bios` | BIOS value | `string` | `rom` only |
| `item.size` | Size | `long?` | `rom` only |
| `item.crc` | CRC32 hash | `string` | `rom` only |
| `item.md5` | MD5 hash | `string` | `disk`, `media`, and `rom` only |
| `item.ripemd160` | RIPEMD160 hash | `string` | `rom` only (Only available in .NET Framework 4.8 builds) |
| `item.sha1` | SHA-1 hash | `string` | `disk`, `media`, and `rom` only |
| `item.sha256` | SHA-256 hash | `string` | `media` and `rom` only |
| `item.sha384` | SHA-384 hash | `string` | `rom` only |
| `item.sha512` | SHA-512 hash | `string` | `rom` only |
| `item.spamsum` | SpamSum fuzzy hash | `string` | `media` and `rom` only |
| `item.merge` | Name of item in parent set to merge with | `string` | `disk` and `rom` only |
| `item.region` | Item region, usually referring to in the machine | `string` | `disk`, `release`, and `rom` only |
| `item.offset` | Offset within item to start at | `string` (might be numeric?) | `rom` only |
| `item.date` | Date associated with an item | `string` | `release` and `rom` only |
| `item.status` | Item status | `enum` | `disk` and `rom` only, see [Item Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#item-statuses) for more details about supported values. |
| `item.optional` | Denotes if item is required in the set | `bool?` | `disk` and `rom` only |
| `item.inverted` | Denotes that the included CRC32 value is inverted | `bool?` | `rom` only |
| `item.alt_romname` | Indicates an alternate name for this item | `string` | `rom` only, AttractMode only |
| `item.alt_title` | Indicates an alternate title for this item | `string` | `rom` only, AttractMode only |
| `item.original` | Original value for the item | `string` | `rom` only, openMSX only |
| `item.subtype` | openMSX item subtype | `enum` | `rom` only, openMSX only, see [openMSX Subtypes](https://github.com/SabreTools/SabreTools/wiki/Universal#openmsx-subtypes) for more details about supported values. |
| `item.openmsxtype` | Classified type of item | `string` (might e enum?) | `rom` only, openMSX only |
| `item.remark` | Remark about item | `string` | `rom` only, openMSX only |
| `item.boot` | Boot status? | `string` | `rom` only, openMSX only |
| `item.loadflag` | Load instructions for item | `enum` | `rom` only, SoftwareList only, see [Loadflags](https://github.com/SabreTools/SabreTools/wiki/Universal#loadflags) for more details about supported values. |
| `item.value` | Item value (changes with item type) | `string` | `condition`, `info`, `rom`, and `sharedfeat` only, SoftwareList only |
| `item.index` | Indexed order of item | `string` (might be numeric?) | `disk` only, ListXML only |
| `item.writable` | Writable flag of item | `bool?` | `disk` only, ListXML and SoftwareList only |
| `item.default` | Default status of item | `bool?` | `adjuster`, `biosset`, `ramoption`, and `release` only |
| `item.analog.mask` | Mask value for an item | `string` | `analog` only |
| `item.description` | Item description | `string` | `biosset` only |
| `item.tag` | Tag value for the item | `string` | `chip`, `condition`, `configuration`, `device`, `dipswitch`, `display`, and `port` only |
| `item.chiptype` | Chip type | `enum` | `chip` only, see [Chip Types](https://github.com/SabreTools/SabreTools/wiki/Universal#chip-types) for more details about supported values.
| `item.clock` | Clock speed for the item | `long?` | `chip` only |
| `item.mask` | Mask value? | `string` | `condition`, `configuration`, and `dipswitch` only |
| `item.relation` | Relationship between values | `enum` | `condition` only, see [Relations](https://github.com/SabreTools/SabreTools/wiki/Universal#relations) for more details about supported values. |
| `item.condition.tag` | Tag for conditions that are under other items | `string` | `condition` only |
| `item.condition.mask` | Mask for conditions that are under other items | `string` | `condition` only |
| `item.condition.relation` | Relation for conditions that are under other items | `enum` | `condition` only, see [Relations](https://github.com/SabreTools/SabreTools/wiki/Universal#relations) for more details about supported values. |
| `item.condition.value` | Value for conditions that are under other items | `string` | `condition` only |
| `item.control.type` | Control type | `string` (might be enum?) | `control` only |
| `item.control.player` | Player ID | `long?` | `control` only | 
| `item.control.buttons` | Button count | `long?` | `control` only |
| `item.control.regbuttons` | Regular button count? | `string` (might be numeric?) | `control` only, not used in latest ListXML so relatively unknown |
| `item.control.minimum` | Minimum value for control | `long?` | `control` only |
| `item.control.maximum` | Maximum value for control | `long?` | `control` only |
| `item.control.sensitivity` | Control sensitivity | `long?` | `control` only |
| `item.control.keydelta` | Control keydelta? | `long?` | `control` only |
| `item.control.reverse` | Whether values are in reverse order | `bool?` | `control` only |
| `item.control.ways` | Number of primary ways for input | `string` | `control` only |
| `item.control.ways2` | Number of secondary ways for input | `string` | `control` only |
| `item.control.ways3` | Number of tertiary ways for input | `string` | `control` only |
| `item.area.name` | Name of the item area | `string` | `dataarea` and `diskarea` only |
| `item.area.size` | Size of the item area | `long?` | `dataarea` only |
| `item.area.width` | Byte width of the item area | `long?` | `dataarea` only |
| `item.area.endianness` | Endianness of the item area | `enum` | `dataarea` only, see [Endianness](https://github.com/SabreTools/SabreTools/wiki/Universal#endianness) for more details about supported values. |
| `item.devicetype` | Device type for the item | `string` (might be enum?) | `device` only |
| `item.fixedimage` | Fixed image? | `string` | `device` only |
| `item.mandatory` | Mandatory flag | `string` (Only value seen is `1` and seems to be used like `bool?`) | `device` only |
| `item.interface` | Interface the item relates to | `string` | `device` only |
| `item.displaytype` | Display type | `enum` | `display` only, see [Display Types](https://github.com/SabreTools/SabreTools/wiki/Universal#display-types) for more details about supported values. |
| `item.rotate` | Display rotation | `long?` (Generally only 0, 90, 180, and 270) | `display` only |
| `item.flipx` | Determines if display is flipped on X-axis | `bool?` | `display` only |
| `item.width` | Display width | `long?` | `display` only |
| `item.height` | Display height | `long?` | `display` only |
| `item.refresh` | Display refresh rate | `double?` | `display` only |
| `item.pixclock` | Display pixel clock | `long?` | `display` only |
| `item.htotal` | Total horizontal lines | `long?` | `display` only |
| `item.hbend` | Horizontal blank end | `long?` | `display` only |
| `item.hbstart` | Horizontal blank start | `long?` | `display` only |
| `item.vtotal` | Total vertical lines | `long?` | `display` only |
| `item.vbend` | Vertical blank end | `long?` | `display` only |
| `item.vbstart` | Vertical blank start | `long?` | `display` only |
| `item.supportstatus` | Support status of item | `enum` | `driver` only, see [Support Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#support-statuses) for more details about supported values. |
| `item.emulationstatus` | Emulation status of item | `enum` | `driver` only, see [Support Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#support-statuses) for more details about supported values. |
| `item.cocktailstatus` | Cocktail mode status of item | `enum` | `driver` only, see [Support Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#support-statuses) for more details about supported values. |
| `item.savestatestatus` | Save state status of item | `enum` | `driver` only, see [Supported](https://github.com/SabreTools/SabreTools/wiki/Universal#supported) for more details about supported values. |
| `item.extension.name` | Extension represented by the item | `string` | `extension` only |
| `item.featuretype` | Type of feature | `enum` | `feature` only, see [Feature Types](https://github.com/SabreTools/SabreTools/wiki/Universal#feature-types) for more details about supported values. |
| `item.featurestatus` | Status of feature | `enum` | `feature` only, see [Feature Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#feature-statuses) for more details about supported values. |
| `item.featureoverall` | Overall status of feature | `string` | `feature` only, see [Feature Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#feature-statuses) for more details about supported values. |
| `item.service` | Service enabled for item | `bool?` | `input` only |
| `item.tilt` | Tilt enabled for item | `bool?` | `input` only |
| `item.players` | Number of players supported for item | `long?` | `input` only |
| `item.coins` | Number of coins needed for item | `long?` | `input` only |
| `item.instance.name` | Name of item instance | `string` | `instance` only |
| `item.instance.briefname` | Short name for item instance? | `string` | `instance` only |
| `item.location.name` | Location name | `string` | `location` only (`conflocation` and `diplocation`) |
| `item.location.number` | Location ID | `string` (might be numeric?) | `location` only (`conflocation` and `diplocation`) |
| `item.location.inverted` | Determines if state is inverted | `bool?` | `location` only (`conflocation` and `diplocation`) |
| `item.part.name` | Name part of item | `string` | `part` only |
| `item.part.interface` | Interface for part of item | `string` | `part` only |
| `item.part.feature.name` | Name for the internal feature | `string` | `partfeature` only |
| `item.part.feature.value` | Value for the internal feature | `string` | `partfeature` only |
| `item.content` | Contents of the item | `string` | `ramoption` only (not a field, rather the contents of the XML tag) |
| `item.language` | One language for the machine as an item | `string` | `release` only |
| `item.setting.name` or `item.value.name` | Determines name of setting | `string` | `setting` only (`confsetting` or `dipvalue`) |
| `item.setting.value` or `item.value.value` | Determines value of setting | `string` | `setting` only (`confsetting` or `dipvalue`) |
| `item.setting.default` or `item.value.default` | Determines if setting is default or not | `bool?` | `setting` only (`confsetting` or `dipvalue`) |
| `item.slotoption.name` | Represents the name of the option | `string` | `slotoption` only |
| `item.slotoption.devicename` | Represents the device set related to the option | `string` | `slotoption` only |
| `item.slotoption.default` | Determines if option is default or not | `bool?` | `slotoption` only |
| `item.softwarelist.status` | Support status for the softawre list | `enum` | `softwarelist` only, see [SoftwareList Statuses](https://github.com/SabreTools/SabreTools/wiki/Universal#softwarelist-statuses) for more details about supported values. |
| `item.filter` | Name or extension filter | `string` | `softwarelist` only |
| `item.channels` | Number of audio channels | `long?` | `sound` only |

### Filtering

In general, filters are flexible tools that can be used to narrow down the set of items in a DatFile to an impressive degree. However, without the knowledge of how these filters work, it can be difficult to create a set that do what you intend. Here are a few pointers about filtering that may help you along:
- Filter expressions will look like `--filter=key:value` or `--filter=!key:value` most of the time. Each `key` is a [Field name](https://github.com/SabreTools/SabreTools/wiki/Universal#fields). Each value will vary on the type of field you are applying the filter to.
- Filters of the form `key:value` mean that only items that match this filter will be included in the output
- Filters of the form `!key:value` mean that only items that don't match this filter will be included in the output
- Filters on `bool?` fields may use `true` or `false` as values. The `?` just denotes that the value is considered optional internally
- Filters on `double?` and `long?` fields are still of the form `key:value` or `!key:value`, with the exception that the `value` can be prefixed by `<`, `>`, or `=`. By default, values passed in for one of these fields will be treated the same as the `=` case. Please note that negation still applies, so a filter of the form `!key:>value` would mean values that are less than or equal would pass.
- Filters on `enum` fields usually have a set number of inputs that are accepted and will usually default to an invalid state if the input doesn't match. Please check each [Field](https://github.com/SabreTools/SabreTools/wiki/Universal#fields) for a list of acceptable input values.
- Filters on `string` fields may use either a direct string match (useful for very specific values) or even C#-Regex statements. For more information about Regex, please see [.NET Regular Expressions](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions).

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

This section is for (mostly) Field-related values that have a concrete list of possible inputs. This section is a work in progress.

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