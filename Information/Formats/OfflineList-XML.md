# OfflineList XML Format

Yet another XML-based format was used by the mostly-defunct file manager [OfflineList](http://offlinelist.free.fr/) and is wholly incompatible with other XML formats. This format is unique in a few ways that make it more desirable for frontends and scene releases: it includes information about screenshots, release info, emulation info, and allows for multiple file extensions. A major downside is that it only relies on the CRC hash for included files which makes it more prone to incorrect matches.

There are not many file managers that still use this format, though as previously mentioned, there are some emulators and frontends that use its advanced features. SabreTools can read and partially write to this format.

## Example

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

## Document Type Definition (DTD)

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
