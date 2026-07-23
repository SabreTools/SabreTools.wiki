# Logiqx XML Format

Originally based on work by [Logiqx](http://www.logiqx.com/), this file format that uses XML instead of the proprietary [ClrMamePro format](https://github.com/SabreTools/SabreTools/wiki/ClrMamePro). This makes parsing it much easier since it can be read by any XML parser and requires a strict format to be followed. However, this same structure makes it difficult to add information to or create by hand since each item has to be wrapped in the proper XML tags. Also note that the newer versions of the RomCenter DAT format use this as a basis and can be used interchangeably.

## Example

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

## Original Document Type Definition (DTD)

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

## Document Type Definition (DTD)

The Logiqx XML format has been modified by so many projects and people that the above DTD no longer represents the actual extent of the supported fields and types. Below is a modified version of the DTD that includes all currently-documented extensions to the format. The types of `game` and `machine` had different meanings originally, but now are treated as aliases for the same type. In the DTD below, only `game` is defined to cut down on repetition. As far as I know, this complete version of the DTD is not published anywhere else.

    <!DOCTYPE logiqx [
    <!ELEMENT datafile (header?, game+, dir*)>
        <!ATTLIST datafile build CDATA #IMPLIED>
        <!ATTLIST datafile debug (yes|no) "no">
        <!ATTLIST datafile schemaLocation CDATA #IMPLIED>
        <!ELEMENT header (id?, name, description, rootdir?, category?, version, date?, author, email?, homepage?, url?, comment?, subset?, type?, romvault?, clrmamepro?, romcenter?)>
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
            <!ELEMENT subset (#PCDATA)>
            <!ELEMENT type (#PCDATA)>
            <!ELEMENT romvault EMPTY>
                <!ATTLIST romvault header CDATA #IMPLIED>
                <!ATTLIST romvault forcemerging (none|split|merged|nonmerged|fullmerged|device|full) "split">
                <!ATTLIST romvault forcenodump (obsolete|required|ignore) "obsolete">
                <!ATTLIST romvault forcepacking (zip|unzip) "zip">
                <!ATTLIST romvault dir (noautodir|nogame)>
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
            <!ATTLIST game type (dir|zip|7z)>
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
                <!ATTLIST rom blake3 CDATA #IMPLIED>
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
