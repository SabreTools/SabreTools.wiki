# MAME List XML Format

Due to the need to document an exceedingly high number of different pieces of data, [MAME](http://mamedev.org/) uses their own version of an XML DAT format to store their information. Nearly every version supports outputting this by running `mame.exe -listxml`. There are some parts that are similar and compatible with the [Logiqx XML format](https://github.com/SabreTools/SabreTools/wiki/Logiqx-XML), but overall, they should not be considered 100% interchangeable.

## Example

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

## Document Type Definition (DTD)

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
