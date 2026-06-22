# DatFile Formats

This page contains information about the various DatFile formats that are available.

For features that allow for writing out to a DatFile, see the following table for values and the DatFile formats they relate to:

| Value | Description |
| ----- | ----------- |
| `all` | All available DatFile types |
| `ado, archive` | [Archive.org](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#archiveorg-format) |
| `am, attractmode` | [AttractMode](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#attractmode-format) |
| `cmp, clrmamepro` | [ClrMamePro](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#clrmamepro-format) |
| `csv` | [Standardized CSV](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#standardized-csv-ssv-and-tsv-formats) |
| `dc, doscenter` | [DOSCenter](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#doscenter-format) |
| `everdrive, smdb` | [Everdrive SMDB](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#everdrive-smdb-format) |
| `json, sj, sabrejson` | [SabreDAT JSON Format](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sabredat-json-format) |
| `lr, listrom` | [MAME Listrom](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#mame-listroms-format) |
| `lx, listxml` | [MAME ListXML](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#mame-list-xml-format) |
| `md2` | [MD2 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `md4` | [MD4 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `md5` | [MD5 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `miss, missfile` | [Missfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#missfile-format) |
| `msx, openmsx` | [openMSX](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#openmsx-xml-format) |
| `ol, offlinelist` | [OfflineList](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#offlinelist-xml-format) |
| `rc, romcenter` | [RomCenter](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#romcenter-format) |
| `ripemd128` | **NOT CURRENTLY IMPLEMENTED** [RIPEMD128 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `ripemd160` | **NOT CURRENTLY IMPLEMENTED** [RIPEMD160 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sd, sabredat, sx, sabrexml` | [SabreDAT XML Format](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sabredat-xml-format) |
| `sfv` | [SFV Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sha1` | [SHA-1 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sha256` | [SHA-256 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sha384` | [SHA-384 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sha512` | [SHA-512 Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `sl, softwarelist` | [SoftwareList](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#mame-software-list-xml-format) |
| `spamsum` | [SpamSum Hashfile](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#sfv-hashing-formats) |
| `ssv` | [Standardized SSV](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#standardized-csv-ssv-and-tsv-formats) |
| `tsv` | [Standardized TSV](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#standardized-csv-ssv-and-tsv-formats) |
| `xml, logiqx` | [Logiqx](https://github.com/SabreTools/SabreTools/wiki/DatFile-Formats#logiqx-xml-format) |

More formats may be supported in the future if they contain hash information. Please open a [GitHub issue](https://github.com/SabreTools/SabreTools/issues) or a [pull request](https://github.com/SabreTools/SabreTools/pulls) to add more support.

## Archive.org Format

[Archive.org](https://archive.org/) is a well-known and respected digital library for almost everything that you could possibly think of. Each of the uploads includes an XML file list that has a lot of the same information that can be found in other DAT formats, including size and hashes.

### Example

This is an example file that contains one variant of the `file` element that actually includes hashes. Not all elements include hashes and not all tags are used in each `file` type. Unfortunately, there are no indicators of the "type" of `file` outside of the contents.

    <?xml version="1.0" encoding="utf-8"?>
    <files>
        <file name="rom.bin" source="original">
            <mtime>1621688177</mtime>
            <size>1024</size>
            <md5>c41d8cd98f00b204e9800998ecf8427e</md5>
            <crc32>deadbeef</crc32>
            <sha1>ca39a3ee5e6b4b0d3255bfef95601890afd80709</sha1>
            <format>Unknown</format>
            <original>rom2.bin</original>
            <rotation>0</rotation>
            <summation>md5</summation>
        </file>
    </files>

### Document Type Definition (DTD)

This is a full DTD based on research into the format. As far as I am aware, there is no official DTD or XSD available.

    <!DOCTYPE archive [
    <!ELEMENT files (file+)>
        <!ELEMENT file (name?, source?, btih?, mtime?, size?, md5?, crc32?, sha1?, filecount?, format?, original?, summation?, matrix_number?, collection-catalog-number?, publisher?, comment?, asr_detected_lang?, asr_detected_lang_conf?, asr_transcribed_lang?, whisper_asr_module_version?, whisper_model_hash?, whisper_model_name?, whisper_version?, cloth_cover_detection_module_version?, hocr_char_to_word_hocr_version?, hocr_char_to_word_module_version?, hocr_fts_text_hocr_version?, hocr_fts_text_module_version?, hocr_pageindex_hocr_version?, hocr_pageindex_module_version?, ocr?, ocr_converted?, ocr_detected_lang?, ocr_detected_lang_conf?, ocr_detected_script?, ocr_detected_script_conf?, ocr_module_version?, ocr_parameters?, pdf_module_version?, word_conf_0_10?, word_conf_11_20?, word_conf_21_30?, word_conf_31_40?, word_conf_41_50?, word_conf_51_60?, word_conf_61_70?, word_conf_71_80?, word_conf_81_90?, word_conf_91_100?, album?, artist?, bitrate?, creator?, height?, length?, preview-image?, rotation?, title?, track?, width?)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT source (#CDATA)>
            <!ELEMENT btih (#CDATA)>
            <!ELEMENT mtime (#CDATA)>
            <!ELEMENT size (#CDATA)>
            <!ELEMENT md5 (#CDATA)>
            <!ELEMENT crc32 (#CDATA)>
            <!ELEMENT sha1 (#CDATA)>
            <!ELEMENT filecount (#CDATA)>
            <!ELEMENT format (#CDATA)>
            <!ELEMENT original (#CDATA)>
            <!ELEMENT summation (#CDATA)>
            <!ELEMENT matrix_number (#CDATA)>
            <!ELEMENT collection-catalog-number (#CDATA)>
            <!ELEMENT publisher (#CDATA)>
            <!ELEMENT comment (#CDATA)>
            <!ELEMENT asr_detected_lang (#CDATA)>
            <!ELEMENT asr_detected_lang_conf (#CDATA)>
            <!ELEMENT asr_transcribed_lang (#CDATA)>
            <!ELEMENT whisper_asr_module_version (#CDATA)>
            <!ELEMENT whisper_model_hash (#CDATA)>
            <!ELEMENT whisper_model_name (#CDATA)>
            <!ELEMENT whisper_version (#CDATA)>
            <!ELEMENT cloth_cover_detection_module_version (#CDATA)>
            <!ELEMENT hocr_char_to_word_hocr_version (#CDATA)>
            <!ELEMENT hocr_char_to_word_module_version (#CDATA)>
            <!ELEMENT hocr_fts_text_hocr_version (#CDATA)>
            <!ELEMENT hocr_fts_text_module_version (#CDATA)>
            <!ELEMENT hocr_pageindex_hocr_version (#CDATA)>
            <!ELEMENT hocr_pageindex_module_version (#CDATA)>
            <!ELEMENT ocr (#CDATA)>
            <!ELEMENT ocr_converted (#CDATA)>
            <!ELEMENT ocr_detected_lang (#CDATA)>
            <!ELEMENT ocr_detected_lang_conf (#CDATA)>
            <!ELEMENT ocr_detected_script (#CDATA)>
            <!ELEMENT ocr_detected_script_conf (#CDATA)>
            <!ELEMENT ocr_module_version (#CDATA)>
            <!ELEMENT ocr_parameters (#CDATA)>
            <!ELEMENT pdf_module_version (#CDATA)>
            <!ELEMENT word_conf_0_10 (#CDATA)>
            <!ELEMENT word_conf_11_20 (#CDATA)>
            <!ELEMENT word_conf_21_30 (#CDATA)>
            <!ELEMENT word_conf_31_40 (#CDATA)>
            <!ELEMENT word_conf_41_50 (#CDATA)>
            <!ELEMENT word_conf_51_60 (#CDATA)>
            <!ELEMENT word_conf_61_70 (#CDATA)>
            <!ELEMENT word_conf_71_80 (#CDATA)>
            <!ELEMENT word_conf_81_90 (#CDATA)>
            <!ELEMENT word_conf_91_100 (#CDATA)>
            <!ELEMENT album (#CDATA)>
            <!ELEMENT artist (#CDATA)>
            <!ELEMENT bitrate (#CDATA)>
            <!ELEMENT creator (#CDATA)>
            <!ELEMENT height (#CDATA)>
            <!ELEMENT length (#CDATA)>
            <!ELEMENT preview-image (#CDATA)>
            <!ELEMENT rotation (#CDATA)>
            <!ELEMENT title (#CDATA)>
            <!ELEMENT track (#CDATA)>
            <!ELEMENT width? (#CDATA)>
    ]>

## AttractMode Format

[AttractMode](http://attractmode.org/) is an emulator frontend that allows an end user to set up multiple emulators for easy access. For some reason, AttractMode has its own DAT format that is SSV-derived. Here is the current list of fields in the order that they are parsed:

| Value | Notes |
| --- | --- |
| #Name / #Romname |  |
| Title |  |
| Emulator |  |
| CloneOf |  |
| Year |  |
| Manufacturer |  |
| Category |  |
| Players |  |
| Rotation |  |
| Control |  |
| Status |  |
| DisplayCount |  |
| DisplayType |  |
| AltRomname |  |
| AltTitle |  |
| Extra |  |
| Buttons |  |
| Favorite | Only included if first field is called "#Romname" |
| Tags | Only included if first field is called "#Romname" |
| PlayedCount | Only included if first field is called "#Romname" |
| PlayedTime | Only included if first field is called "#Romname" |
| FileIsAvailable | Only included if first field is called "#Romname" |

All of these are the column names that should be the first line of the DAT, which takes one of two forms:

    #Name;Title;Emulator;CloneOf;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons

or

    #Romname;Title;Emulator;Cloneof;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons;Favourite;Tags;PlayedCount;PlayedTime;FileIsAvailable

### Example

Here is a manfuactured example of an AttractMode file to briefly demonstrate the layout. Please note that it uses the "short" header version from above and does not include all fields. Empty fields are just denoted by two `;` being next to one another.

    #Name;Title;Emulator;CloneOf;Year;Manufacturer;Category;Players;Rotation;Control;Status;DisplayCount;DisplayType;AltRomname;AltTitle;Extra;Buttons
    machineb;abc.bin;MAME;machinea;19xx;Game Maker;Arcade;4;0;4-button;good;1;raster;;;;6

## ClrMamePro Format

The [ClrMamePro](https://mamedev.emulab.it/clrmamepro/) DAT format is considered to be easy to manually edit and create because of its straightforward syntax. However, because it is proprietary, a custom parser has to be written for it. All information below is sourced from [http://www.logiqx.com/DatFAQs/CMPro.php](http://www.logiqx.com/DatFAQs/CMPro.php)

### Example

This is a simple example of a ClrMamePro DAT, showcasing the unique way that it handles fields and values.

    clrmamepro (
        name "DATNAME"
        description "DESCRIPTION"
        version "VERSION"
        comment "COMMENT"
        author "AUTHOR"
        forcemerging none|split|full
        forcezipping yes|no
    )

    game (
        name "NAME"
        romof "ROMPARENT"
        cloneof "CLONEPARENT"
        description "DESCRIPTION"
        year YEAR
        manufacturer "MANUFACTURER"
        rom ( name "ROMNAME" merge "PARENTROM" size SIZE crc CRC md5 MD5 sha1 SHA1 )
        disk ( name "DISKNAME" md5 MD5 sha1 SHA1 )
        sampleof "SAMPLE PARENT"
        sample 1.wav
        sample 2.wav
    )
    
    resource (
        name "NAME"
        description "DESCRIPTION"
        year YEAR
        rom ( name "ROMNAME" size SIZE crc CRC md5 MD5 sha1 SHA1 )
    )

    info (
        source "Data source name and date"
    )

### Document Type Definition (DTD)

Even though ClrMamePro is not an XML-based format, it is still useful to see a structural definition in this format. The types of `game`, `machine`, `resource`, and `set` had different meanings originally, but now are treated as aliases for the same type. In the DTD below, only `game` is defined to cut down on repetition. As far as I am aware, there is no official specification available.

    <!DOCTYPE clrmamepro [
    <!ELEMENT (clrmamepro?, game*, machine*, resource*, set*, info?)>
        <!ELEMENT clrmamepro (name?, description?, rootdir?, category?, version?, date?, author?, homepage?, url?, comment?, type?, forcemerging?, forcezipping?, forcepacking?)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT description (#CDATA)>
            <!ELEMENT rootdir (#CDATA)>
            <!ELEMENT category (#CDATA)>
            <!ELEMENT version (#CDATA)>
            <!ELEMENT date (#CDATA)>
            <!ELEMENT author (#CDATA)>
            <!ELEMENT homepage (#CDATA)>
            <!ELEMENT url (#CDATA)>
            <!ELEMENT comment (#CDATA)>
            <!ELEMENT header (#CDATA)>
            <!ELEMENT type (#CDATA)>
            <!ELEMENT forcemerging (none|split|merged|nonmerged|fullmerged|device|full) "split">
            <!ELEMENT forcezipping (yes|no) "yes">
            <!ELEMENT forcepacking (zip|unzip) "zip">
        <!ELEMENT game (name, description?, driverstatus?, year?, manufacturer?, category?, cloneof?, romof?, sampleof?, release*, biosset*, rom*, disk*, media*, sample*, archive*, chip*, video*, sound?, input?, dipswitch*, driver?)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT description (#CDATA)>
            <!ELEMENT driverstatus (#CDATA)>
            <!ELEMENT year (#CDATA)>
            <!ELEMENT manufacturer (#CDATA)>
            <!ELEMENT category (#CDATA)>
            <!ELEMENT cloneof (#CDATA)>
            <!ELEMENT romof (#CDATA)>
            <!ELEMENT sampleof (#CDATA)>
            <!ELEMENT release EMPTY>
                <!ATTLIST release name CDATA #REQUIRED>
                <!ATTLIST release region CDATA #REQUIRED>
                <!ATTLIST release language CDATA #IMPLIED>
                <!ATTLIST release date CDATA #IMPLIED>
                <!ATTLIST release default (yes|no) "no">
            <!ELEMENT biosset EMPTY>
                <!ATTLIST biosset name CDATA #REQUIRED>
                <!ATTLIST biosset description CDATA #REQUIRED>
                <!ATTLIST biosset default (yes|no) "no">
            <!ELEMENT rom EMPTY>
                <!ATTLIST rom name CDATA #REQUIRED>
                <!ATTLIST rom size CDATA #REQUIRED>
                <!ATTLIST rom crc CDATA #IMPLIED>
                <!ATTLIST rom md2 CDATA #IMPLIED>
                <!ATTLIST rom md4 CDATA #IMPLIED>
                <!ATTLIST rom md5 CDATA #IMPLIED>
                <!ATTLIST rom ripemd128 CDATA #IMPLIED>
                <!ATTLIST rom ripemd160 CDATA #IMPLIED>
                <!ATTLIST rom sha1 CDATA #IMPLIED>
                <!ATTLIST rom sha256 CDATA #IMPLIED>
                <!ATTLIST rom sha384 CDATA #IMPLIED>
                <!ATTLIST rom sha512 CDATA #IMPLIED>
                <!ATTLIST rom spamsum CDATA #IMPLIED>
                <!ATTLIST rom xxh3_64 CDATA #IMPLIED>
                <!ATTLIST rom xxh3_128 CDATA #IMPLIED>
                <!ATTLIST rom merge CDATA #IMPLIED>
                <!ATTLIST rom status (none|good|baddump|nodump|verified) "good">
                <!ATTLIST rom region CDATA #IMPLIED>
                <!ATTLIST rom flags CDATA #IMPLIED>
                <!ATTLIST rom offs CDATA #IMPLIED>
                <!ATTLIST rom serial CDATA #IMPLIED>
                <!ATTLIST rom header CDATA #IMPLIED>
                <!ATTLIST rom date CDATA #IMPLIED>
                <!ATTLIST rom inverted (yes|no) "no">
                <!ATTLIST rom mia (yes|no) "no">
            <!ELEMENT disk EMPTY>
                <!ATTLIST disk name CDATA #REQUIRED>
                <!ATTLIST disk md5 CDATA #IMPLIED>
                <!ATTLIST disk sha1 CDATA #IMPLIED>
                <!ATTLIST disk merge CDATA #IMPLIED>
                <!ATTLIST disk status (none|good|baddump|nodump|verified) "good">
                <!ATTLIST disk flags CDATA #IMPLIED>
            <!ELEMENT media EMPTY>
                <!ATTLIST media name CDATA #REQUIRED>
                <!ATTLIST media md5 CDATA #IMPLIED>
                <!ATTLIST media sha1 CDATA #IMPLIED>
                <!ATTLIST media sha256 CDATA #IMPLIED>
                <!ATTLIST media spamsum CDATA #IMPLIED>
            <!ELEMENT sample EMPTY>
                <!ATTLIST sample name CDATA #REQUIRED>
            <!ELEMENT archive EMPTY>
                <!ATTLIST archive name CDATA #REQUIRED>
            <!ELEMENT chip EMPTY>
                <!ATTLIST chip type (cpu|audio) #REQUIRED>
                <!ATTLIST chip name CDATA #REQUIRED>
                <!ATTLIST chip flags CDATA #IMPLIED>
                <!ATTLIST chip clock CDATA #IMPLIED>
            <!ELEMENT video EMPTY>
                <!ATTLIST video screen (raster|vector) #REQUIRED>
                <!ATTLIST video orientation (vertical|horizontal) #REQUIRED>
                <!ATTLIST video x CDATA #IMPLIED>
                <!ATTLIST video y CDATA #IMPLIED>
                <!ATTLIST video aspectx CDATA #IMPLIED>
                <!ATTLIST video aspecty CDATA #IMPLIED>
                <!ATTLIST video freq CDATA #IMPLIED>
            <!ELEMENT sound EMPTY>
                <!ATTLIST sound channels CDATA #REQUIRED>
            <!ELEMENT input EMPTY>
                <!ATTLIST input players CDATA #REQUIRED>
                <!ATTLIST input control CDATA #IMPLIED>
                <!ATTLIST input buttons CDATA #REQUIRED>
                <!ATTLIST input coins CDATA #IMPLIED>
                <!ATTLIST input tilt (yes|no) "no">
                <!ATTLIST input service (yes|no) "no">
            <!ELEMENT dipswitch EMPTY>
                <!ATTLIST dipswitch name CDATA #REQUIRED>
                <!ATTLIST dipswitch entry ENTITIES #IMPLIED>
                <!ATTLIST dipswitch default (yes|no) "no">
            <!ELEMENT driver EMPTY>
                <!ATTLIST driver status (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver color (good|imperfect|preliminary) #IMPLIED>
                <!ATTLIST driver sound (good|imperfect|preliminary) #IMPLIED>
                <!ATTLIST driver palettesize CDATA #IMPLIED>
                <!ATTLIST driver blit (plain|dirty) #IMPLIED>
        <!ELEMENT info (source*)>
            <!ELEMENT source (#CDATA)>
    ]>

## DOSCenter Format

The [DOSCenter](http://totaldoscollection.org/DOSCenter/) DAT format is heavily based on the above ClrMamePro format with the notable differences being the lack of higher-order hashes by default and the inclusion of a `date` field. It is largely compatible with ClrMamePro formats but tend to miss a lot of the more common fields, especially the `disk` and `resource` types

### Example

This is a simple DOSCenter file with a single entry. This example includes the `sha1` extension that was added for RomVault on request.

    doscenter (
        name "DATNAME"
        description "DESCRIPTION"
        version "VERSION"
        comment "COMMENT"
        author "AUTHOR"
    )

    game (
        name "NAME"
        description "DESCRIPTION"
        year YEAR
        rom ( name "ROMNAME" size SIZE crc CRC sha1 SHA1 date DATE )
    )

### Document Type Definition (DTD)

Even though DOSCenter is not an XML-based format, it is still useful to see a structural definition in this format. As far as I am aware, there is no official specification available.

    <!DOCTYPE doscenter [
    <!ELEMENT (doscenter?, game*)>
        <!ELEMENT doscenter (name?, description?, version?, date?, author?, homepage?, comment?)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT description (#CDATA)>
            <!ELEMENT version (#CDATA)>
            <!ELEMENT date (#CDATA)>
            <!ELEMENT author (#CDATA)>
            <!ELEMENT homepage (#CDATA)>
            <!ELEMENT comment (#CDATA)>
        <!ELEMENT game (name, file*)>
            <!ELEMENT name (#CDATA)>
            <!ELEMENT file EMPTY>
                <!ATTLIST file name CDATA #REQUIRED>
                <!ATTLIST file size CDATA #REQUIRED>
                <!ATTLIST file crc CDATA #IMPLIED>
                <!ATTLIST file sha1 CDATA #IMPLIED>
                <!ATTLIST file date CDATA #IMPLIED>
    ]>

## Everdrive SMDB Format

The [Everdrive SMDB](https://github.com/SmokeMonsterPacks/EverDrive-Packs-Lists-Database) format is a tab-separated format which has the unique feature of natively including SHA-256 hashes. This makes it largely incompatible with other existing formats since the highest-order hash usually supported is SHA-1. These are another tailor-made format specific to the associated project. Another notable aspect is that there are no sizes included by default, making the combination of hashes the only source of truth

### Example

This is a minimal example taken from an actual SMDB file. Note that the order of fields is: SHA-256, Path, SHA-1, MD5, CRC-32. These examples leave off the optional size, which would come after CRC-32.

    11a486ccc36d81d435d97d50331cebbe7d62e3cfcdd582fed6e5c5b7cc5e0607    Atari 2600/1 US A-M/3-D Tic-Tac-Toe (USA).a26    21d983f2f52b84c22ecae84b0943678ae2c31c10    0db4f4150fecf77e4ce72ca4d04c052f    58805709
    c9dfed23d2f3c23735b51d55d609179b686187669d458ffbb4f5960627e028d8    Atari 2600/1 US A-M/Acid Drop (USA).a26    d7c62df8300a68b21ce672cfaa4d0f2f4b3d0ce1    17ee23e5da931be82f733917adcb6386    14cddac7
    f7dfe0d2deab3dedb62832d4648dae7159f7e2080ccec200333a63e2ab3659c4    Atari 2600/1 US A-M/Action Force (USA).a26    9e6fb047ee9fa0a454ca23673ed9693430032dc6    b9f6fa399b8cd386c235983ec45e4355    896446cf

## Logiqx XML Format

Originally based on work by [Logiqx](http://www.logiqx.com/), this file format that uses XML instead of the proprietary ClrMamePro format. This makes parsing it much easier since it can be read by any XML parser and requires a strict format to be followed. However, this same structure makes it difficult to add information to or create by hand since each item has to be wrapped in the proper XML tags. Also note that the newer versions of the RomCenter DAT format use this as a basis and can be used interchangeably.

### Example

This is a highly-customized example file that showcases a lot of stuff that basically would never be used alongside one another. It also doesn't showcase many of the extensions that are documented in the DTD below.

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE datafile PUBLIC "-//Logiqx//DTD ROM Management Datafile//EN" "http://www.logiqx.com/Dats/datafile.dtd">

    <datafile build="" debug="no|yes">
        <header>
            <name>REQUIRED</name>
            <description>REQUIRED</description>
            <category></category>
            <version>REQUIRED</version>
            <date></date>
            <author>REQUIRED</author>
            <email></email>
            <homepage></homepage>
            <url></url>
            <comment></comment>
            <clrmamepro header="" forcemerging="split|none|full" forcenodump="obsolete|required|ignore" forcepacking="zip|unzip" />
            <romcenter plugin="" rommode="split|merged|unmerged" biosmode="split|merged|unmerged" samplemode="merged|unmerged" lockrommode="no|yes" lockbiosmode="no|yes" locksamplemode="no|yes" />
        </header>
    
        <game name="REQUIRED, MULTIPLE game ALLOWED" sourcefile="" isbios="no|yes" cloneof="" romof="" sampleof="" board="" rebuildto="">
            <comment>MULTIPLE ALLOWED</comment>
            <description>REQUIRED</description>
            <year></year>
            <manufacturer></manufacturer>
            <release name="REQUIRED, MULTIPLE release ALLOWED" region="REQUIRED" language="REQUIRED" date="REQUIRED" default="no|yes" />
            <biosset name="REQUIRED, MULTIPLE biosset ALLOWED" description="REQUIRED" default="no|yes" />
            <rom name="REQUIRED, MULTIPLE rom ALLOWED" size="REQUIRED" crc="" sha1="" md5="" merge="" status="good|baddump|nodump|verified" date="" />
            <disk name="REQUIRED, MULTIPLE disk ALLOWED" sha1="" md5="" merge="" status="good|baddump|nodump|verified" />
            <sample name="REQUIRED, MULTIPLE sample ALLOWED" />
            <archive name="REQUIRED, MULTIPLE archive ALLOWED" />
        </game>
    </datafile>

### Original Document Type Definition (DTD)

The official DTD for the Logiqx XML format is as follows.

    <!--
       ROM Management Datafile - DTD

       For further information, see: http://www.logiqx.com/

       This DTD module is identified by the PUBLIC and SYSTEM identifiers:

       PUBLIC "-//Logiqx//DTD ROM Management Datafile//EN"
       SYSTEM "http://www.logiqx.com/Dats/datafile.dtd"

       $Revision: 1.5 $
       $Date: 2008/10/28 21:39:16 $

    -->

    <!ELEMENT datafile (header?, game+)>
        <!ATTLIST datafile build CDATA #IMPLIED>
        <!ATTLIST datafile debug (yes|no) "no">
        <!ELEMENT header (name, description, category?, version, date?, author, email?, homepage?, url?, comment?, clrmamepro?, romcenter?)>
            <!ELEMENT name (#PCDATA)>
            <!ELEMENT description (#PCDATA)>
            <!ELEMENT category (#PCDATA)>
            <!ELEMENT version (#PCDATA)>
            <!ELEMENT date (#PCDATA)>
            <!ELEMENT author (#PCDATA)>
            <!ELEMENT email (#PCDATA)>
            <!ELEMENT homepage (#PCDATA)>
            <!ELEMENT url (#PCDATA)>
            <!ELEMENT comment (#PCDATA)>
            <!ELEMENT clrmamepro EMPTY>
                <!ATTLIST clrmamepro header CDATA #IMPLIED>
                <!ATTLIST clrmamepro forcemerging (none|split|full) "split">
                <!ATTLIST clrmamepro forcenodump (obsolete|required|ignore) "obsolete">
                <!ATTLIST clrmamepro forcepacking (zip|unzip) "zip">
            <!ELEMENT romcenter EMPTY>
                <!ATTLIST romcenter plugin CDATA #IMPLIED>
                <!ATTLIST romcenter rommode (merged|split|unmerged) "split">
                <!ATTLIST romcenter biosmode (merged|split|unmerged) "split">
                <!ATTLIST romcenter samplemode (merged|unmerged) "merged">
                <!ATTLIST romcenter lockrommode (yes|no) "no">
                <!ATTLIST romcenter lockbiosmode (yes|no) "no">
                <!ATTLIST romcenter locksamplemode (yes|no) "no">
        <!ELEMENT game (comment*, description, year?, manufacturer?, release*, biosset*, rom*, disk*, sample*, archive*)>
            <!ATTLIST game name CDATA #REQUIRED>
            <!ATTLIST game sourcefile CDATA #IMPLIED>
            <!ATTLIST game isbios (yes|no) "no">
            <!ATTLIST game cloneof CDATA #IMPLIED>
            <!ATTLIST game romof CDATA #IMPLIED>
            <!ATTLIST game sampleof CDATA #IMPLIED>
            <!ATTLIST game board CDATA #IMPLIED>
            <!ATTLIST game rebuildto CDATA #IMPLIED>
            <!ELEMENT year (#PCDATA)>
            <!ELEMENT manufacturer (#PCDATA)>
            <!ELEMENT release EMPTY>
                <!ATTLIST release name CDATA #REQUIRED>
                <!ATTLIST release region CDATA #REQUIRED>
                <!ATTLIST release language CDATA #IMPLIED>
                <!ATTLIST release date CDATA #IMPLIED>
                <!ATTLIST release default (yes|no) "no">    
            <!ELEMENT biosset EMPTY>
                <!ATTLIST biosset name CDATA #REQUIRED>
                <!ATTLIST biosset description CDATA #REQUIRED>
                <!ATTLIST biosset default (yes|no) "no">
            <!ELEMENT rom EMPTY>
                <!ATTLIST rom name CDATA #REQUIRED>
                <!ATTLIST rom size CDATA #REQUIRED>
                <!ATTLIST rom crc CDATA #IMPLIED>
                <!ATTLIST rom sha1 CDATA #IMPLIED>
                <!ATTLIST rom md5 CDATA #IMPLIED>
                <!ATTLIST rom merge CDATA #IMPLIED>
                <!ATTLIST rom status (baddump|nodump|good|verified) "good">
                <!ATTLIST rom date CDATA #IMPLIED>
            <!ELEMENT disk EMPTY>
                <!ATTLIST disk name CDATA #REQUIRED>
                <!ATTLIST disk sha1 CDATA #IMPLIED>
                <!ATTLIST disk md5 CDATA #IMPLIED>
                <!ATTLIST disk merge CDATA #IMPLIED>
                <!ATTLIST disk status (baddump|nodump|good|verified) "good">
            <!ELEMENT sample EMPTY>
                <!ATTLIST sample name CDATA #REQUIRED>
            <!ELEMENT archive EMPTY>
                <!ATTLIST archive name CDATA #REQUIRED>

### Document Type Definition (DTD)

The Logiqx XML format has been modified by so many projects and people that the above DTD no longer represents the actual extent of the supported fields and types. Below is a modified version of the DTD that includes all currently-documented extensions to the format. The types of `game` and `machine` had different meanings originally, but now are treated as aliases for the same type. In the DTD below, only `game` is defined to cut down on repetition. As far as I know, this complete version of the DTD is not published anywhere else.

    <!DOCTYPE logiqx [
    <!ELEMENT datafile (header?, game+, dir*)>
        <!ATTLIST datafile build CDATA #IMPLIED>
        <!ATTLIST datafile debug (yes|no) "no">
        <!ATTLIST datafile schemaLocation CDATA #IMPLIED>
        <!ELEMENT header (id?, name, description, rootdir?, category?, version, date?, author, email?, homepage?, url?, comment?, type?, clrmamepro?, romcenter?)>
            <!ELEMENT id (#PCDATA)>
            <!ELEMENT name (#PCDATA)>
            <!ELEMENT description (#PCDATA)>
            <!ELEMENT rootdir (#PCDATA)>
            <!ELEMENT category (#PCDATA)>
            <!ELEMENT version (#PCDATA)>
            <!ELEMENT date (#PCDATA)>
            <!ELEMENT author (#PCDATA)>
            <!ELEMENT email (#PCDATA)>
            <!ELEMENT homepage (#PCDATA)>
            <!ELEMENT url (#PCDATA)>
            <!ELEMENT comment (#PCDATA)>
            <!ELEMENT type (#PCDATA)>
            <!ELEMENT clrmamepro EMPTY>
                <!ATTLIST clrmamepro header CDATA #IMPLIED>
                <!ATTLIST clrmamepro forcemerging (none|split|merged|nonmerged|fullmerged|device|full) "split">
                <!ATTLIST clrmamepro forcenodump (obsolete|required|ignore) "obsolete">
                <!ATTLIST clrmamepro forcepacking (zip|unzip) "zip">
            <!ELEMENT romcenter EMPTY>
                <!ATTLIST romcenter plugin CDATA #IMPLIED>
                <!ATTLIST romcenter rommode (none|split|merged|unmerged|fullmerged|device|full) "split">
                <!ATTLIST romcenter biosmode (none|split|merged|unmerged|fullmerged|device|full) "split">
                <!ATTLIST romcenter (none|split|merged|unmerged|fullmerged|device|full) "merged">
                <!ATTLIST romcenter lockrommode (yes|no) "no">
                <!ATTLIST romcenter lockbiosmode (yes|no) "no">
                <!ATTLIST romcenter locksamplemode (yes|no) "no">
        <!ELEMENT game (comment*, description, year?, manufacturer?, publisher?, serial?, version?, category*, trurip?, release*, biosset*, rom*, disk*, media*, device_ref*, sample*, archive*, driver?, softwarelist*, url?, hash?)>
            <!ATTLIST game name CDATA #REQUIRED>
            <!ATTLIST game sourcefile CDATA #IMPLIED>
            <!ATTLIST game isbios (yes|no) "no">
            <!ATTLIST game isdevice (yes|no) "no">
            <!ATTLIST game ismechanical (yes|no) "no">
            <!ATTLIST game cloneof CDATA #IMPLIED>
            <!ATTLIST game romof CDATA #IMPLIED>
            <!ATTLIST game sampleof CDATA #IMPLIED>
            <!ATTLIST game board CDATA #IMPLIED>
            <!ATTLIST game rebuildto CDATA #IMPLIED>
            <!ATTLIST game id CDATA #IMPLIED>
            <!ATTLIST game cloneofid CDATA #IMPLIED>
            <!ATTLIST game runnable (no|partial|yes) "no">
            <!ELEMENT description (#PCDATA)>
            <!ELEMENT year (#PCDATA)>
            <!ELEMENT manufacturer (#PCDATA)>
            <!ELEMENT publisher (#PCDATA)>
            <!ELEMENT serial (#PCDATA)>
            <!ELEMENT version (#PCDATA)>
            <!ELEMENT category (#PCDATA)>
            <!ELEMENT trurip (titleid?, publisher?, developer?, year?, genre?, subgenre?, ratings?, score?, players?, enabled?, crc?, source?, cloneof?, relatedto?)>
                <!ELEMENT titleid (#PCDATA)>
                <!ELEMENT publisher (#PCDATA)>
                <!ELEMENT developer (#PCDATA)>
                <!ELEMENT year (#PCDATA)>
                <!ELEMENT genre (#PCDATA)>
                <!ELEMENT subgenre (#PCDATA)>
                <!ELEMENT ratings (#PCDATA)>
                <!ELEMENT score (#PCDATA)>
                <!ELEMENT players (#PCDATA)>
                <!ELEMENT enabled (#PCDATA)>
                <!ELEMENT crc (#PCDATA)>
                <!ELEMENT source (#PCDATA)>
                <!ELEMENT cloneof (#PCDATA)>
                <!ELEMENT relatedto (#PCDATA)>
            <!ELEMENT release EMPTY>
                <!ATTLIST release name CDATA #REQUIRED>
                <!ATTLIST release region CDATA #REQUIRED>
                <!ATTLIST release language CDATA #IMPLIED>
                <!ATTLIST release date CDATA #IMPLIED>
                <!ATTLIST release default (yes|no) "no">
            <!ELEMENT biosset EMPTY>
                <!ATTLIST biosset name CDATA #REQUIRED>
                <!ATTLIST biosset description CDATA #REQUIRED>
                <!ATTLIST biosset default (yes|no) "no">
            <!ELEMENT rom EMPTY>
                <!ATTLIST rom name CDATA #REQUIRED>
                <!ATTLIST rom size CDATA #REQUIRED>
                <!ATTLIST rom crc CDATA #IMPLIED>
                <!ATTLIST rom md2 CDATA #IMPLIED>
                <!ATTLIST rom md4 CDATA #IMPLIED>
                <!ATTLIST rom md5 CDATA #IMPLIED>
                <!ATTLIST rom ripemd128 CDATA #IMPLIED>
                <!ATTLIST rom ripemd160 CDATA #IMPLIED>
                <!ATTLIST rom sha1 CDATA #IMPLIED>
                <!ATTLIST rom sha256 CDATA #IMPLIED>
                <!ATTLIST rom sha384 CDATA #IMPLIED>
                <!ATTLIST rom sha512 CDATA #IMPLIED>
                <!ATTLIST rom spamsum CDATA #IMPLIED>
                <!ATTLIST rom xxh3_64 CDATA #IMPLIED>
                <!ATTLIST rom xxh3_128 CDATA #IMPLIED>
                <!ATTLIST rom merge CDATA #IMPLIED>
                <!ATTLIST rom status (baddump|nodump|good|verified) "good">
                <!ATTLIST rom serial CDATA #IMPLIED>
                <!ATTLIST rom header CDATA #IMPLIED>
                <!ATTLIST rom date CDATA #IMPLIED>
                <!ATTLIST rom inverted (yes|no) "no">
                <!ATTLIST rom mia (yes|no) "no">
            <!ELEMENT disk EMPTY>
                <!ATTLIST disk name CDATA #REQUIRED>
                <!ATTLIST disk md5 CDATA #IMPLIED>
                <!ATTLIST disk sha1 CDATA #IMPLIED>
                <!ATTLIST disk merge CDATA #IMPLIED>
                <!ATTLIST disk status (baddump|nodump|good|verified) "good">
                <!ATTLIST disk region CDATA #IMPLIED>
            <!ELEMENT media EMPTY>
                <!ATTLIST media name CDATA #REQUIRED>
                <!ATTLIST media md5 CDATA #IMPLIED>
                <!ATTLIST media sha1 CDATA #IMPLIED>
                <!ATTLIST media sha256 CDATA #IMPLIED>
                <!ATTLIST media spamsum CDATA #IMPLIED>
            <!ELEMENT device_ref EMPTY>
                <!ATTLIST device_ref name CDATA #REQUIRED>
            <!ELEMENT sample EMPTY>
                <!ATTLIST sample name CDATA #REQUIRED>
            <!ELEMENT archive EMPTY>
                <!ATTLIST archive name CDATA #REQUIRED>
            <!ELEMENT driver EMPTY>
                <!ATTLIST driver status (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver emulation (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver cocktail (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver savestate (supported|unsupported) #REQUIRED>
                <!ATTLIST driver requiresartwork (yes|no) "no">
                <!ATTLIST driver unofficial (yes|no) "no">
                <!ATTLIST driver nosoundhardware (yes|no) "no">
                <!ATTLIST driver incomplete (yes|no) "no">
            <!ELEMENT softwarelist EMPTY>
                <!ATTLIST softwarelist tag CDATA #REQUIRED>
                <!ATTLIST softwarelist name CDATA #REQUIRED>
                <!ATTLIST softwarelist status (original|compatible) #REQUIRED>
                <!ATTLIST softwarelist filter CDATA #IMPLIED>
            <!ELEMENT url (#PCDATA)>
            <!ELEMENT hash (#PCDATA)>
        <!ELEMENT dir (dir*, game*)>
            <!ATTLIST dir name CDATA #REQUIRED>
    ]>

## MAME Listroms Format

In more recent builds of [MAME](http://mamedev.org/), it is possible to run the command `mame.exe -listroms` and have it output a human-readable format that shows what files are needed for a given game. This tends to be the only way that this type of file is generated and for good reason: it is probably the worst type of file to parse for a program even though it is well-structured. The only things included in this are the file names, their CRC and SHA-1 (if available) followed by some basic text for bad and missing dumps.

One final note: As far as I am aware, SabreTools is the only program that can read from and convert to this DAT format. Not that many users will be taking advantage of this.

### Example

For the sake of being complete, here is an example of a properly created MAME Listroms file. Note the complete absence of a header.

    ROMs required for driver "GAMEWITHROMS".
    Name                                   Size Checksum
    goodfile.1                             2048 CRC(8e68533e) SHA1(a257c556d31691068ed5c991f1fb2b51da4826db)
    badfile.u34                              32 BAD CRC(1d298cb0) SHA1(bb0bb62365402543e3154b9a77be9c75010e6abc) BAD_DUMP
    whererufile.h1                          279 NO GOOD DUMP KNOWN

    ROMs required for driver "GAMEWITHCHDS".
    Name                                   Size Checksum
    legitdisk                                   SHA1(0123456789012345678901234567890123456789)
    notsolegitdisk                              BAD SHA1(da39a3ee5e6b4b0d3255bfef95601890afd80709) BAD_DUMP
    missingdisk                                 NO GOOD DUMP KNOWN

    No ROMs required for device "INTERNALDEVICE".

## MAME List XML Format

Due to the need to document an exceedingly high number of different pieces of data, [MAME](http://mamedev.org/) uses their own version of an XML DAT format to store their information. Nearly every version supports outputting this by running `mame.exe -listxml`. There are some parts that are similar and compatible with the Logiqx XML format, but overall, they should not be considered 100% interchangeable.

### Example

This is a severely-trimmed output from an older version of MAME. Most of the unique item types are showcased here along with how nested and complicated it can all get.

    <!-- DTD normally goes here, see next section for more details -->
    <mame build="0.189 (mame0189)" debug="no" mameconfig="10">
        <machine name="005" sourcefile="segag80r.cpp" sampleof="005">
            <description>005</description>
            <year>1981</year>
            <manufacturer>Sega</manufacturer>
            <rom name="1346b.cpu-u25" size="2048" crc="8e68533e" sha1="a257c556d31691068ed5c991f1fb2b51da4826db" region="maincpu" offset="0"/>
            ...
            <device_ref name="z80"/>
            ...
            <sample name="lexplode"/>
            ...
            <chip type="cpu" tag="maincpu" name="Z80" clock="3867000"/>
            ...
            <display tag="screen" type="raster" rotate="270" width="256" height="224" refresh="59.998138" pixclock="5156000" htotal="328" hbend="0" hbstart="256" vtotal="262" vbend="0" vbstart="224" />
            <sound channels="1"/>
            <input players="2" coins="2" service="yes">
                <control type="joy" player="1" buttons="1" ways="4"/>
                ...
            </input>
            <dipswitch name="Coin A" tag="D1D0" mask="15">
                <diplocation name="SW2" number="8"/>
                ...
                <dipvalue name="4 Coins/1 Credit" value="0"/>
                ...
            </dipswitch>
            ...
            <port tag=":D1D0">
            </port>
            ...
            <driver status="imperfect" emulation="good" color="good" sound="imperfect" graphic="good" savestate="unsupported"/>
            <feature type="sound" status="imperfect"/>
        </machine>
        ...
    </mame>

### Document Type Definition (DTD)

Below is the DTD as included at the top of every Listxml generated DAT including the one above. Please note that there are both `m1` and `mess` variants of this format as well. For the sake of compatibility, all should be assumed to have this same DTD layout.

    <!DOCTYPE mame [
    <!ELEMENT mame (machine+)>
        <!ATTLIST mame build CDATA #IMPLIED>
        <!ATTLIST mame debug (yes|no) "no">
        <!ATTLIST mame mameconfig CDATA #REQUIRED>
        <!ELEMENT machine (description, year?, manufacturer?, biosset*, rom*, disk*, device_ref*, sample*, chip*, display*, sound?, input?, dipswitch*, configuration*, port*, adjuster*, driver?, feature*, device*, slot*, softwarelist*, ramoption*)>
            <!ATTLIST machine name CDATA #REQUIRED>
            <!ATTLIST machine sourcefile CDATA #IMPLIED>
            <!ATTLIST machine isbios (yes|no) "no">
            <!ATTLIST machine isdevice (yes|no) "no">
            <!ATTLIST machine ismechanical (yes|no) "no">
            <!ATTLIST machine runnable (yes|no) "yes">
            <!ATTLIST machine cloneof CDATA #IMPLIED>
            <!ATTLIST machine romof CDATA #IMPLIED>
            <!ATTLIST machine sampleof CDATA #IMPLIED>
            <!ELEMENT description (#PCDATA)>
            <!ELEMENT year (#PCDATA)>
            <!ELEMENT manufacturer (#PCDATA)>
            <!ELEMENT biosset EMPTY>
                <!ATTLIST biosset name CDATA #REQUIRED>
                <!ATTLIST biosset description CDATA #REQUIRED>
                <!ATTLIST biosset default (yes|no) "no">
            <!ELEMENT rom EMPTY>
                <!ATTLIST rom name CDATA #REQUIRED>
                <!ATTLIST rom bios CDATA #IMPLIED>
                <!ATTLIST rom size CDATA #REQUIRED>
                <!ATTLIST rom crc CDATA #IMPLIED>
                <!ATTLIST rom sha1 CDATA #IMPLIED>
                <!ATTLIST rom merge CDATA #IMPLIED>
                <!ATTLIST rom region CDATA #IMPLIED>
                <!ATTLIST rom offset CDATA #IMPLIED>
                <!ATTLIST rom status (baddump|nodump|good) "good">
                <!ATTLIST rom optional (yes|no) "no">
            <!ELEMENT disk EMPTY>
                <!ATTLIST disk name CDATA #REQUIRED>
                <!ATTLIST disk sha1 CDATA #IMPLIED>
                <!ATTLIST disk merge CDATA #IMPLIED>
                <!ATTLIST disk region CDATA #IMPLIED>
                <!ATTLIST disk index CDATA #IMPLIED>
                <!ATTLIST disk writable (yes|no) "no">
                <!ATTLIST disk status (baddump|nodump|good) "good">
                <!ATTLIST disk optional (yes|no) "no">
            <!ELEMENT device_ref EMPTY>
                <!ATTLIST device_ref name CDATA #REQUIRED>
            <!ELEMENT sample EMPTY>
                <!ATTLIST sample name CDATA #REQUIRED>
            <!ELEMENT chip EMPTY>
                <!ATTLIST chip name CDATA #REQUIRED>
                <!ATTLIST chip tag CDATA #IMPLIED>
                <!ATTLIST chip type (cpu|audio) #REQUIRED>
                <!ATTLIST chip clock CDATA #IMPLIED>
            <!ELEMENT display EMPTY>
                <!ATTLIST display tag CDATA #IMPLIED>
                <!ATTLIST display type (raster|vector|lcd|unknown) #REQUIRED>
                <!ATTLIST display rotate (0|90|180|270) #IMPLIED>
                <!ATTLIST display flipx (yes|no) "no">
                <!ATTLIST display width CDATA #IMPLIED>
                <!ATTLIST display height CDATA #IMPLIED>
                <!ATTLIST display refresh CDATA #REQUIRED>
                <!ATTLIST display pixclock CDATA #IMPLIED>
                <!ATTLIST display htotal CDATA #IMPLIED>
                <!ATTLIST display hbend CDATA #IMPLIED>
                <!ATTLIST display hbstart CDATA #IMPLIED>
                <!ATTLIST display vtotal CDATA #IMPLIED>
                <!ATTLIST display vbend CDATA #IMPLIED>
                <!ATTLIST display vbstart CDATA #IMPLIED>
            <!ELEMENT sound EMPTY>
                <!ATTLIST sound channels CDATA #REQUIRED>
            <!ELEMENT input (control*)>
                <!ATTLIST input service (yes|no) "no">
                <!ATTLIST input tilt (yes|no) "no">
                <!ATTLIST input players CDATA #REQUIRED>
                <!ATTLIST input coins CDATA #IMPLIED>
                <!ELEMENT control EMPTY>
                    <!ATTLIST control type CDATA #REQUIRED>
                    <!ATTLIST control player CDATA #IMPLIED>
                    <!ATTLIST control buttons CDATA #IMPLIED>
                    <!ATTLIST control reqbuttons CDATA #IMPLIED>
                    <!ATTLIST control minimum CDATA #IMPLIED>
                    <!ATTLIST control maximum CDATA #IMPLIED>
                    <!ATTLIST control sensitivity CDATA #IMPLIED>
                    <!ATTLIST control keydelta CDATA #IMPLIED>
                    <!ATTLIST control reverse (yes|no) "no">
                    <!ATTLIST control ways CDATA #IMPLIED>
                    <!ATTLIST control ways2 CDATA #IMPLIED>
                    <!ATTLIST control ways3 CDATA #IMPLIED>
            <!ELEMENT dipswitch (diplocation*, dipvalue*)>
                <!ATTLIST dipswitch name CDATA #REQUIRED>
                <!ATTLIST dipswitch tag CDATA #REQUIRED>
                <!ATTLIST dipswitch mask CDATA #REQUIRED>
                <!ELEMENT diplocation EMPTY>
                    <!ATTLIST diplocation name CDATA #REQUIRED>
                    <!ATTLIST diplocation number CDATA #REQUIRED>
                    <!ATTLIST diplocation inverted (yes|no) "no">
                <!ELEMENT dipvalue EMPTY>
                    <!ATTLIST dipvalue name CDATA #REQUIRED>
                    <!ATTLIST dipvalue value CDATA #REQUIRED>
                    <!ATTLIST dipvalue default (yes|no) "no">
            <!ELEMENT configuration (conflocation*, confsetting*)>
                <!ATTLIST configuration name CDATA #REQUIRED>
                <!ATTLIST configuration tag CDATA #REQUIRED>
                <!ATTLIST configuration mask CDATA #REQUIRED>
                <!ELEMENT conflocation EMPTY>
                    <!ATTLIST conflocation name CDATA #REQUIRED>
                    <!ATTLIST conflocation number CDATA #REQUIRED>
                    <!ATTLIST conflocation inverted (yes|no) "no">
                <!ELEMENT confsetting EMPTY>
                    <!ATTLIST confsetting name CDATA #REQUIRED>
                    <!ATTLIST confsetting value CDATA #REQUIRED>
                    <!ATTLIST confsetting default (yes|no) "no">
            <!ELEMENT port (analog*)>
                <!ATTLIST port tag CDATA #REQUIRED>
                <!ELEMENT analog EMPTY>
                    <!ATTLIST analog mask CDATA #REQUIRED>
            <!ELEMENT adjuster EMPTY>
                <!ATTLIST adjuster name CDATA #REQUIRED>
                <!ATTLIST adjuster default CDATA #REQUIRED>
            <!ELEMENT driver EMPTY>
                <!ATTLIST driver status (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver emulation (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver color (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver sound (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver graphic (good|imperfect|preliminary) #REQUIRED>
                <!ATTLIST driver cocktail (good|imperfect|preliminary) #IMPLIED>
                <!ATTLIST driver protection (good|imperfect|preliminary) #IMPLIED>
                <!ATTLIST driver savestate (supported|unsupported) #REQUIRED>
            <!ELEMENT feature EMPTY>
                <!ATTLIST feature type (protection|palette|graphics|sound|controls|keyboard|mouse|microphone|camera|disk|printer|lan|wan|timing) #REQUIRED>
                <!ATTLIST feature status (unemulated|imperfect) #IMPLIED>
                <!ATTLIST feature overall (unemulated|imperfect) #IMPLIED>
            <!ELEMENT device (instance*, extension*)>
                <!ATTLIST device type CDATA #REQUIRED>
                <!ATTLIST device tag CDATA #IMPLIED>
                <!ATTLIST device fixed_image CDATA #IMPLIED>
                <!ATTLIST device mandatory CDATA #IMPLIED>
                <!ATTLIST device interface CDATA #IMPLIED>
                <!ELEMENT instance EMPTY>
                    <!ATTLIST instance name CDATA #REQUIRED>
                    <!ATTLIST instance briefname CDATA #REQUIRED>
                <!ELEMENT extension EMPTY>
                    <!ATTLIST extension name CDATA #REQUIRED>
            <!ELEMENT slot (slotoption*)>
                <!ATTLIST slot name CDATA #REQUIRED>
                <!ELEMENT slotoption EMPTY>
                    <!ATTLIST slotoption name CDATA #REQUIRED>
                    <!ATTLIST slotoption devname CDATA #REQUIRED>
                    <!ATTLIST slotoption default (yes|no) "no">
            <!ELEMENT softwarelist EMPTY>
                <!ATTLIST softwarelist name CDATA #REQUIRED>
                <!ATTLIST softwarelist status (original|compatible) #REQUIRED>
                <!ATTLIST softwarelist filter CDATA #IMPLIED>
            <!ELEMENT ramoption (#PCDATA)>
                <!ATTLIST ramoption default CDATA #IMPLIED>
    ]>

The absolutely incredible number of options that any given item can have shows just how many different machine types this DAT format supports. Only MAME and similar projects currently create this DAT format due to most of the fields and options being unnecessary for other applications.

## MAME Software List XML Format

Alongsize the ListXML format above, MAME and MESS both include software list DATs included in the `hash` folder. These have a semi-distinct set of features compared to ListXML and are not considered interchangable.

### Document Type Definition (DTD)

Below is the DTD provided in each `hash` folder.

    <!ELEMENT softwarelist (software+)>
        <!ATTLIST softwarelist name CDATA #REQUIRED>
        <!ATTLIST softwarelist description CDATA #IMPLIED>
        <!ELEMENT software (description, year, publisher, info*, sharedfeat*, part*)>
            <!ATTLIST software name CDATA #REQUIRED>
            <!ATTLIST software cloneof CDATA #IMPLIED>
            <!ATTLIST software supported (yes|partial|no) "yes">
            <!ELEMENT description (#PCDATA)>
            <!ELEMENT year (#PCDATA)>
            <!ELEMENT publisher (#PCDATA)>
            <!ELEMENT info EMPTY>
                <!ATTLIST info name CDATA #REQUIRED>
                <!ATTLIST info value CDATA #IMPLIED>
            <!ELEMENT sharedfeat EMPTY>
                <!ATTLIST sharedfeat name CDATA #REQUIRED>
                <!ATTLIST sharedfeat value CDATA #IMPLIED>
            <!ELEMENT part (feature*, dataarea*, diskarea*, dipswitch*)>
                <!ATTLIST part name CDATA #REQUIRED>
                <!ATTLIST part interface CDATA #REQUIRED>
                <!-- feature is used to store things like pcb-type, mapper type, etc. Specific values depend on the system. -->
                <!ELEMENT feature EMPTY>
                    <!ATTLIST feature name CDATA #REQUIRED>
                    <!ATTLIST feature value CDATA #IMPLIED>
                <!ELEMENT dataarea (rom*)>
                    <!ATTLIST dataarea name CDATA #REQUIRED>
                    <!ATTLIST dataarea size CDATA #REQUIRED>
                    <!ATTLIST dataarea width (8|16|32|64) "8">
                    <!ATTLIST dataarea endianness (big|little) "little">
                    <!ELEMENT rom EMPTY>
                        <!ATTLIST rom name CDATA #IMPLIED>
                        <!ATTLIST rom size CDATA #IMPLIED>
                        <!ATTLIST rom crc CDATA #IMPLIED>
                        <!ATTLIST rom sha1 CDATA #IMPLIED>
                        <!ATTLIST rom offset CDATA #IMPLIED>
                        <!ATTLIST rom value CDATA #IMPLIED>
                        <!ATTLIST rom status (baddump|nodump|good) "good">
                        <!ATTLIST rom loadflag (load16_byte|load16_word|load16_word_swap|load32_byte|load32_word|load32_word_swap|load32_dword|load64_word|load64_word_swap|reload|fill|continue|reload_plain|ignore) #IMPLIED>
                <!ELEMENT diskarea (disk*)>
                    <!ATTLIST diskarea name CDATA #REQUIRED>
                    <!ELEMENT disk EMPTY>
                        <!ATTLIST disk name CDATA #REQUIRED>
                        <!ATTLIST disk sha1 CDATA #IMPLIED>
                        <!ATTLIST disk status (baddump|nodump|good) "good">
                        <!ATTLIST disk writeable (yes|no) "no">
                <!ELEMENT dipswitch (dipvalue*)>
                    <!ATTLIST dipswitch name CDATA #REQUIRED>
                    <!ATTLIST dipswitch tag CDATA #REQUIRED>
                    <!ATTLIST dipswitch mask CDATA #REQUIRED>
                    <!ELEMENT dipvalue EMPTY>
                        <!ATTLIST dipvalue name CDATA #REQUIRED>
                        <!ATTLIST dipvalue value CDATA #REQUIRED>
                        <!ATTLIST dipvalue default (yes|no) "no">

## Missfile Format

Missfiles are the simplest of the formats, generally only including a list of game or item names that are missing. This is based on the [GoodTools](http://cowering.blogspot.com/) missfile format where generally each "game" was associated with an item. The only additional support included in SabreTools is the ability to have SHA-1 missfiles, if based off of a Romba-style depot

    gamename1
    gamename2
    gamename3
    gamename4

## OfflineList XML Format

Yet another XML-based format was used by the mostly-defunct file manager [OfflineList](http://offlinelist.free.fr/) and is wholly incompatible with other XML formats. This format is unique in a few ways that make it more desirable for frontends and scene releases: it includes information about screenshots, release info, emulation info, and allows for multiple file extensions. A major downside is that it only relies on the CRC hash for included files which makes it more prone to incorrect matches.

There are not many file managers that still use this format, though as previously mentioned, there are some emulators and frontends that use its advanced features. SabreTools can read and partially write to this format.

### Example

This is a fairly comprehensive example of an OfflineList DAT. Note that the metadata layout for any given file is different that other formats where the extension defines what hash is being used.

    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <dat xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="datas.xsd">
        <configuration>
            <datName>DATNAME</datName>
            <datVersion>VERSION</datVersion>
            <system>CONSOLE</system>
            <screenshotsWidth>1024</screenshotsWidth>
            <screenshotsHeight>768</screenshotsHeight>
            <infos>
                <title visible="false" inNamingOption="true" default="false"/>
                <location visible="true" inNamingOption="true" default="true"/>
                <publisher visible="true" inNamingOption="true" default="true"/>
                <sourceRom visible="true" inNamingOption="true" default="true"/>
                <saveType visible="true" inNamingOption="true" default="true"/>
                <romSize visible="true" inNamingOption="true" default="true"/>
                <releaseNumber visible="true" inNamingOption="true" default="false"/>
                <languageNumber visible="true" inNamingOption="true" default="false"/>
                <comment visible="true" inNamingOption="true" default="false"/>
                <romCRC visible="true" inNamingOption="true" default="true"/>
                <im1CRC visible="true" inNamingOption="false" default="false"/>
                <im2CRC visible="true" inNamingOption="false" default="false"/>
                <languages visible="true" inNamingOption="true" default="true"/>
            </infos>
            <canOpen>
                <extension>.bin</extension>
                <extension>.img</extension>
                <extension>.dsk</extension>
            </canOpen>
            <newDat>
                <datVersionURL>URL_TO_VERSION_FILE</datVersionURL>
                <datURL fileName="FILENAME">URL_TO_NEWEST_VERSION</datURL>
                <imURL>URL_TO_IMAGES</imURL>
            </newDat>
            <search>
                <to value="location" default="true" auto="true"/>
                <to value="romSize" default="true" auto="false">
                    <find operation="=" value="1048576">8Mbits</find>
                    <find operation="=" value="2097152">16Mbits</find>
                    <find operation="=" value="4194304">32Mbits</find>
                    <find operation="=" value="8388608">64Mbits</find>
                    <find operation="=" value="16777216">128Mbits</find>
                    <find operation="=" value="33554432">256Mbits</find>
                    <find operation="=" value="67108864">512Mbits</find>
                    <find operation="=" value="134217728">1024Mbits</find>
                    <find operation="=" value="268435456">2048Mbits</find>
                    <find operation="=" value="536870912">4096Mbits</find>
                </to>
                <to value="languages" default="true" auto="true"/>
                <to value="saveType" default="true" auto="false">
                    <find operation="inNoCase" value="EEPROM - 4 kbit">Eeprom - 4 kbit</find>
                    <find operation="inNoCase" value="EEPROM - 64 kbit">Eeprom - 64 kbit</find>
                    <find operation="inNoCase" value="EEPROM - 512 kbit">Eeprom - 512 kbit</find>
                    <find operation="inNoCase" value="FLASH - 2 mbit">Flash - 2 mbit</find>
                    <find operation="inNoCase" value="FLASH - 4 mbit">Flash - 4 mbit</find>
                    <find operation="inNoCase" value="FLASH - 8 mbit">Flash - 8 mbit</find>
                    <find operation="inNoCase" value="FLASH - 64 mbit">Flash - 64 mbit</find>
                    <find operation="inNoCase" value="NONE">None</find>
                    <find operation="inNoCase" value="TBC">TBC</find>
                </to>
                <to value="publisher" default="true" auto="true"/>
                <to value="sourceRom" default="true" auto="true"/>
            </search>
            <romTitle>%e %n %o%m</romTitle>
        </configuration>
        <games>
            <game>
                <imageNumber>1</imageNumber>
                <releaseNumber>1</releaseNumber>
                <title>GAMENAME</title>
                <saveType>None</saveType>
                <romSize>16777216</romSize>
                <publisher>PUBLISHER</publisher>
                <location>1</location>
                <sourceRom>RELEASE</sourceRom>
                <language>2</language>
                <files>
                    <romCRC extension=".bin">ABCD01234</romCRC>
                </files>
                <im1CRC>789F71C4</im1CRC>
                <im2CRC>633C8693</im2CRC>
                <comment>x001</comment>
                <duplicateID>30</duplicateID>
            </game>
        </games>
        <gui>
            <images width="478" height="386">
                <image x="0" y="0" width="214" height="384"/>
                <image x="220" y="0" width="256" height="384"/>
            </images>
        </gui>
    </dat>

### Document Type Definition (DTD)

I have been unable to locate an official DTD or XSD for this format, so one created from research is provided here for reference.

    <!DOCTYPE offlinelist [
    <!ELEMENT dat (noNamespaceSchemaLocation?, configuration?, games?, gui?)>
        <!ELEMENT noNamespaceSchemaLocation (#PCDATA)>
        <!ELEMENT configuration (datName?, imFolder?, datVersion?, system?, screenshotsWidth?, screenshotsHeight?, infos?, canOpen?, newDat?, search?, romTitle?)>
            <!ELEMENT datName (#CDATA)>
            <!ELEMENT imFolder (#CDATA)>
            <!ELEMENT datVersion (#CDATA)>
            <!ELEMENT system (#CDATA)>
            <!ELEMENT screenshotsWidth (#CDATA)>
            <!ELEMENT screenshotsHeight (#CDATA)>
            <!ELEMENT infos (title?, location?, publisher?, sourceRom?, saveType?, romSize?, releaseNumber?, imageNumber?, languageNumber?, comment?, romCRC?, im1CRC?, im2CRC?, languages?)>
                <!ELEMENT title EMPTY>
                    <!ATTLIST title visible (true|false) #REQUIRED>
                    <!ATTLIST title inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST title default (true|false) #REQUIRED>
                <!ELEMENT location EMPTY>
                    <!ATTLIST location visible (true|false) #REQUIRED>
                    <!ATTLIST location inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST location default (true|false) #REQUIRED>
                <!ELEMENT publisher EMPTY>
                    <!ATTLIST publisher visible (true|false) #REQUIRED>
                    <!ATTLIST publisher inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST publisher default (true|false) #REQUIRED>
                <!ELEMENT sourceRom EMPTY>
                    <!ATTLIST sourceRom visible (true|false) #REQUIRED>
                    <!ATTLIST sourceRom inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST sourceRom default (true|false) #REQUIRED>
                <!ELEMENT saveType EMPTY>
                    <!ATTLIST saveType visible (true|false) #REQUIRED>
                    <!ATTLIST saveType inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST saveType default (true|false) #REQUIRED>
                <!ELEMENT romSize EMPTY>
                    <!ATTLIST romSize visible (true|false) #REQUIRED>
                    <!ATTLIST romSize inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST romSize default (true|false) #REQUIRED>
                <!ELEMENT releaseNumber EMPTY>
                    <!ATTLIST releaseNumber visible (true|false) #REQUIRED>
                    <!ATTLIST releaseNumber inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST releaseNumber default (true|false) #REQUIRED>
                <!ELEMENT imageNumber EMPTY>
                    <!ATTLIST imageNumber visible (true|false) #REQUIRED>
                    <!ATTLIST imageNumber inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST imageNumber default (true|false) #REQUIRED>
                <!ELEMENT languageNumber EMPTY>
                    <!ATTLIST languageNumber visible (true|false) #REQUIRED>
                    <!ATTLIST languageNumber inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST languageNumber default (true|false) #REQUIRED>
                <!ELEMENT comment EMPTY>
                    <!ATTLIST comment visible (true|false) #REQUIRED>
                    <!ATTLIST comment inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST comment default (true|false) #REQUIRED>
                <!ELEMENT romCRC EMPTY>
                    <!ATTLIST romCRC visible (true|false) #REQUIRED>
                    <!ATTLIST romCRC inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST romCRC default (true|false) #REQUIRED>
                <!ELEMENT im1CRC EMPTY>
                    <!ATTLIST im1CRC visible (true|false) #REQUIRED>
                    <!ATTLIST im1CRC inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST im1CRC default (true|false) #REQUIRED>
                <!ELEMENT im2CRC EMPTY>
                    <!ATTLIST im2CRC visible (true|false) #REQUIRED>
                    <!ATTLIST im2CRC inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST im2CRC default (true|false) #REQUIRED>
                <!ELEMENT languages EMPTY>
                    <!ATTLIST languages visible (true|false) #REQUIRED>
                    <!ATTLIST languages inNamingOption (true|false) #REQUIRED>
                    <!ATTLIST languages default (true|false) #REQUIRED>
            <!ELEMENT canOpen (extension*)>
                <!ELEMENT extension (#CDATA)>
            <!ELEMENT newDat (datVersionURL?, datURL?, imURL)>
                <!ELEMENT datVersionURL (#CDATA)>
                <!ELEMENT datURL (#CDATA)>
                    <!ATTLIST datURL fileName #IMPLIED>
                <!ELEMENT imURL (#CDATA)>
            <!ELEMENT search (to*)>
                <!ELEMENT to (find*)>
                    <!ATTLIST to value #IMPLIED>
                    <!ATTLIST to default (true|false) "false">
                    <!ATTLIST to auto (true|false) "false">
                    <!ELEMENT find (#CDATA)>
                        <!ATTLIST find operation #IMPLIED>
                        <!ATTLIST find value #IMPLIED>
            <!ELEMENT romTitle (#CDATA)>
        <!ELEMENT games (game*)>
            <!ELEMENT game (imageNumber?, releaseNumber?, title?, saveType?, romSize?, publisher?, location?, sourceRom?, language?, files?, im1CRC?, im2CRC?, comment?, duplicateID?)>
                <!ELEMENT imageNumber (#CDATA)>
                <!ELEMENT releaseNumber (#CDATA)>
                <!ELEMENT title (#CDATA)>
                <!ELEMENT saveType (#CDATA)>
                <!ELEMENT romSize (#CDATA)>
                <!ELEMENT publisher (#CDATA)>
                <!ELEMENT location (#CDATA)>
                <!ELEMENT sourceRom (#CDATA)>
                <!ELEMENT language (#CDATA)>
                <!ELEMENT files (romCRC*)>
                    <!ELEMENT romCRC (#CDATA)>
                        <!ATTLIST romCRC extension #IMPLIED>
                <!ELEMENT im1CRC (#CDATA)>
                <!ELEMENT im2CRC (#CDATA)>
                <!ELEMENT comment (#CDATA)>
                <!ELEMENT duplicateID (#CDATA)>
        <!ELEMENT gui (images?)>
            <!ELEMENT images (image*)>
                <!ATTLIST images width #IMPLIED>
                <!ATTLIST images height #IMPLIED>
                <!ELEMENT image EMPTY>
                    <!ATTLIST image x #IMPLIED>
                    <!ATTLIST image y #IMPLIED>
                    <!ATTLIST image width #IMPLIED>
                    <!ATTLIST image height #IMPLIED>
    ]>

## openMSX XML Format

The [openMSX](https://raw.githubusercontent.com/openMSX/openMSX/master/share/softwaredb.xml) XML format is unique to the [openMSX emulator](http://openmsx.org/) and contains many distinctions between items that are not available in other formats. These DATs tend to be used to catalog the available pieces of MSX software and have been tailor-made for this purpose.

### Example

Below is an older, trimmed example taken from a real openMSX software database file.

    <?xml version="1.0" encoding="utf-8"?>
    <!DOCTYPE softwaredb SYSTEM "softwaredb1.dtd">
    <softwaredb timestamp="1590601761">
    <!-- Credits -->
    <![CDATA[
    The softwaredb.xml file contains information about rom mapper types

    - Copyright 2003 Nicolas Beyaert (Initial Database)
    - Copyright 2004-2013 BlueMSX Team
    - Copyright 2005-2020 openMSX Team
    - Generation MSXIDs by www.generation-msx.nl

    - Thanks go out to:
    - - Generation MSX/Sylvester for the incredible source of information
    - p_gimeno and diedel for their help adding and valdiating ROM additions
    - GDX for additional ROM info and validations and corrections


    ]]>
    <software>
        <title>Flipper Slipper</title>
        <system>SVI</system>
        <company>Spectravideo</company>
        <year>1983</year>
        <country>UK</country>
            <dump><rom><hash>7acd00c9053fbf7f7d698485759d170a483b123d</hash><remark>SD-291C</remark></rom></dump>
    </software>
    <software>
        <title>Frantic Freddie</title>
        <system>SVI</system>
        <company>Spectravideo</company>
        <year>1983</year>
        <country>UK</country>
            <dump><rom><hash>60adadb294d5492dfe6ada4b0710c5c31ef3e69c</hash><remark>SD-232C</remark></rom></dump>
    </software>
    </softwarelist>
    <!-- Roms in this XML file:5821 - Created on Wed May 27 2020 - 9:49:32 AKDT-->

### Original Document Type Definition (DTD)

Implied by the header in the example, there is a DTD available directly from [the openMSX GitHub](https://github.com/openMSX/openMSX/blob/master/share/softwaredb1.dtd). It has been mirrored here for convenience.

    <!ELEMENT softwaredb (person*)>
    <!ELEMENT software (title, genmsxid?, system, company,year,country,dump)>
    <!ELEMENT title (#PCDATA)>
    <!ELEMENT genmsxid (#PCDATA)>
    <!ELEMENT system (#PCDATA)>
    <!ELEMENT company (#PCDATA)>
    <!ELEMENT year (#PCDATA)>
    <!ELEMENT country (#PCDATA)>
    <!ELEMENT dump (#PCDATA)>

### Document Type Definition (DTD)

Notably, the official DTD appears to be missing a subset of elements. The DTD that SabreTools uses for parsing can be found here.

    <!ELEMENT softwaredb (software*)>
        <!ATTLIST softwaredb timestamp #IMPLIED>
        <!ELEMENT software (title, genmsxid?, system, company, year, country, dump*)>
            <!ELEMENT title (#PCDATA)>
            <!ELEMENT genmsxid (#PCDATA)>
            <!ELEMENT system (#PCDATA)>
            <!ELEMENT company (#PCDATA)>
            <!ELEMENT year (#PCDATA)>
            <!ELEMENT country (#PCDATA)>
            <!ELEMENT dump (original?, rom?, megarom?, sccpluscart?)>
                <!ELEMENT original (#CDATA)>
                    <!ATTLIST original value #IMPLIED>
                <!ELEMENT rom (start?, type?, hash?, remark?)>
                    <!ELEMENT start (#CDATA)>
                    <!ELEMENT type (#CDATA)>
                    <!ELEMENT hash (#CDATA)>
                    <!ELEMENT remark (#CDATA)>
                <!ELEMENT megarom (start?, type?, hash?, remark?)>
                    <!ELEMENT start (#CDATA)>
                    <!ELEMENT type (#CDATA)>
                    <!ELEMENT hash (#CDATA)>
                    <!ELEMENT remark (#CDATA)>
                <!ELEMENT sccpluscart (start?, type?, hash?, remark?)>
                    <!ELEMENT start (#CDATA)>
                    <!ELEMENT type (#CDATA)>
                    <!ELEMENT hash (#CDATA)>
                    <!ELEMENT remark (#CDATA)>

## RomCenter Format

The [RomCenter](http://www.romcenter.com/) DAT format is not like most of the others since it is derived from standard INI files, but has a strict set of sections and possible name/value pairs. Similar to the ClrMamePro format above, it is meant to be easily created and edited manually but is more easily parsed (in theory) due to the standardized INI format that it follows. The only caveat is that individual file information lines use a special deliminating character (¬) that makes manual editing tricky unless you have that to hand. 

The four different sections have similar usage to what can be found in all other DAT formats, with a special exception being DAT/plugin, which is unique to RomCenter. The CREDITS, DAT, and EMULATOR sections comprise of the header, which also includes the DAT/split and DAT/merge fields, which are the equivalent to `forcemerging split` and `forcemerging merge` in the other formats and are thus mutually exclusive.

Each individual game in the GAMES section are patterned off of the following format:

    ¬parent name¬parent description¬game name¬game description¬rom name¬rom crc¬rom size¬romof name¬merge name¬

### Example

Every part matches to something else that would be found in the other standardized formats. Note the usage of the special character to deliminate. Also note that every line has to contain a reference to the parent set name, so be careful when editing by hand. See below for a complete example of a sample DAT in this format. All information below is sourced from [http://www.logiqx.com/DatFAQs/RomCenter.php](http://www.logiqx.com/DatFAQs/RomCenter.php).

    [CREDITS]
    author=AUTHOR
    version=VERSION
    comment=COMMENT
    email=EMAIL (only in 2.50)
    homepage=HOMEPAGE (only in 2.50)
    url=URL (only in 2.50)
    date=DATE (only in 2.50)
    
    [DAT]
    version=1.92|2.00|2.50
    plugin=|arcade.dll
    split=0|1
    merge=0|1
    
    [EMULATOR]
    refname=DATNAME
    version=DESCRIPTION
    
    [GAMES]
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv0h.bin¬86bb8cb6¬1024¬invaders¬¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv02.bin¬0e159534¬1024¬invaders¬¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.g¬6bfaca4a¬2048¬invaders¬invaders.g¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.f¬0ccead96¬2048¬invaders¬invaders.f¬
    ¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬tv04.m1¬cd2c67f6¬2048¬invaders¬¬

## SabreDAT JSON Format

JSON is a standard object notation that is commonly used in a lot of applications. For the puproses of SabreTools, the SabreDAT JSON format is a near-direct serialization of all possible fields and types, resulting in a middle format that loses as little information as possible. No known managers outside of SabreTools can use this format natively.

## SabreDAT XML Format

XML is a standard object notation that is commonly used in a lot of applications. For the puproses of SabreTools, the SabreDAT XML format is a near-direct serialization of all possible fields and types, resulting in a middle format that loses as little information as possible. No known managers outside of SabreTools can use this format natively.

## SFV Hashing Formats

SFV files are commonly used with scene releases and include the name of the file and a simple CRC hash to compare against. Since SFV files were introduced, there have been other variants for higher-order hashes, such as MD5, RIPEMD160, SHA-1, SHA-256, SHA-384, SHA-512, and SpamSum. These provide a better, more secure hash to compare against, but generally does not take into account size.

These simple hashing files have an extension mirroring the hash that is being used inside, with the exception of SFV which uses CRC32. This means that an MD5 hash file would have the extension .md5, and so forth.

Below is a sample of an SFV file format:

    file.part1 0123ABCD
    file.part2 0123ABCD
    file.part3 0123ABCD
    
Below is a sample of an MD5 (and other higher order hashes):

    d41d8cd98f00b204e9800998ecf8427e file.part1
    d41d8cd98f00b204e9800998ecf8427e file.part2
    d41d8cd98f00b204e9800998ecf8427e file.part3

## Standardized CSV, SSV, and TSV Formats

Comma-Separated Value (CSV), Semicolon-Separated Value (SSV), and Tab-Separated Value (TSV) files are typically used in generic data storage for numerous fields. Storing DAT data is one of the least common uses, but there is a "standardized" format that is used to convert rom data to a usable DAT. The only difference between how the data is stored is the delimiter between each of the pieces of data. Below is a list of recognized columns in the most common order:

    file / filename / file name`, internal-name, description / dat description, game name / game / machine, game description, type, rom / romname / rom name / name, disk / diskname / disk name, size, crc / crc hash, md5 / md5 hash, sha1 / sha-1 / sha1 hash / sha-1 hash, sha256 / sha-256 / sha256 hash / sha-256 hash, sha384 / sha-384 / sha384 hash / sha-384 hash, sha512 / sha-512 / sha512 hash / sha-512 hash, nodump / no dump / status / item status

Any columns that have a '/' in the name mean that these are alternate titles for that column, so only one version is required. Please note that almost any reasonable selection of columns from those below in any order will be detected by SabreTools, but in general, the order that is shown is the one that is most standard.

It is also strongly recommended that this is only used as an input format, since there are no known managers outside of SabreTools that can use this format natively.
