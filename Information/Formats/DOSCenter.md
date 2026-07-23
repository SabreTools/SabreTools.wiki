# DOSCenter Format

The [DOSCenter](http://totaldoscollection.org/DOSCenter/) DAT format is heavily based on the above ClrMamePro format with the notable differences being the lack of higher-order hashes by default and the inclusion of a `date` field. It is largely compatible with ClrMamePro formats but tend to miss a lot of the more common fields, especially the `disk` and `resource` types

## Example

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

## Document Type Definition (DTD)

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
