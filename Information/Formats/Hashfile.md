# SFV and Similar Hashfile Formats

SFV files are commonly used with scene releases and include the name of the file and a simple CRC hash to compare against. Since SFV files were introduced, there have been other variants for higher-order hashes, such as MD5, RIPEMD160, SHA-1, SHA-256, SHA-384, SHA-512, SpamSum, and BLAKE3. These provide a better, more secure hash to compare against, but generally does not take into account size.

These simple hashing files have an extension mirroring the hash that is being used inside, with the exception of SFV which uses CRC32. This means that an MD5 hash file would have the extension .md5, and so forth.

Below is a sample of an SFV file format:

    file.part1 0123ABCD
    file.part2 0123ABCD
    file.part3 0123ABCD
    
Below is a sample of an MD5 (and other higher order hashes):

    d41d8cd98f00b204e9800998ecf8427e file.part1
    d41d8cd98f00b204e9800998ecf8427e file.part2
    d41d8cd98f00b204e9800998ecf8427e file.part3
