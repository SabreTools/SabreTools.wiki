# Standardized CSV, SSV, and TSV Formats

Comma-Separated Value (CSV), Semicolon-Separated Value (SSV), and Tab-Separated Value (TSV) files are typically used in generic data storage for numerous fields. Storing DAT data is one of the least common uses, but there is a "standardized" format that is used to convert rom data to a usable DAT. The only difference between how the data is stored is the delimiter between each of the pieces of data. Below is a list of recognized columns in the most common order:

    file / filename / file name`, internal-name, description / dat description, game name / game / machine, game description, type, rom / romname / rom name / name, disk / diskname / disk name, size, crc / crc hash, md5 / md5 hash, sha1 / sha-1 / sha1 hash / sha-1 hash, sha256 / sha-256 / sha256 hash / sha-256 hash, sha384 / sha-384 / sha384 hash / sha-384 hash, sha512 / sha-512 / sha512 hash / sha-512 hash, nodump / no dump / status / item status

Any columns that have a '/' in the name mean that these are alternate titles for that column, so only one version is required. Please note that almost any reasonable selection of columns from those below in any order will be detected by SabreTools, but in general, the order that is shown is the one that is most standard.

It is also strongly recommended that this is only used as an input format, since there are no known managers outside of SabreTools that can use this format natively.
