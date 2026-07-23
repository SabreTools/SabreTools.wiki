# ClrMamePro Format

The [ClrMamePro](https://mamedev.emulab.it/clrmamepro/) DAT format is considered to be easy to manually edit and create because of its straightforward syntax. However, because it is proprietary, a custom parser has to be written for it. All information below is sourced from [http://www.logiqx.com/DatFAQs/CMPro.php](http://www.logiqx.com/DatFAQs/CMPro.php)

## Example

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

## Document Type Definition (DTD)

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
                <!ATTLIST rom blake3 CDATA #IMPLIED>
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
