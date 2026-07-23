# Everdrive SMDB Format

The [Everdrive SMDB](https://github.com/SmokeMonsterPacks/EverDrive-Packs-Lists-Database) format is a tab-separated format which has the unique feature of natively including SHA-256 hashes. This makes it largely incompatible with other existing formats since the highest-order hash usually supported is SHA-1. These are another tailor-made format specific to the associated project. Another notable aspect is that there are no sizes included by default, making the combination of hashes the only source of truth

## Example

This is a minimal example taken from an actual SMDB file. Note that the order of fields is: SHA-256, Path, SHA-1, MD5, CRC-32. These examples leave off the optional size, which would come after CRC-32.

    11a486ccc36d81d435d97d50331cebbe7d62e3cfcdd582fed6e5c5b7cc5e0607    Atari 2600/1 US A-M/3-D Tic-Tac-Toe (USA).a26    21d983f2f52b84c22ecae84b0943678ae2c31c10    0db4f4150fecf77e4ce72ca4d04c052f    58805709
    c9dfed23d2f3c23735b51d55d609179b686187669d458ffbb4f5960627e028d8    Atari 2600/1 US A-M/Acid Drop (USA).a26    d7c62df8300a68b21ce672cfaa4d0f2f4b3d0ce1    17ee23e5da931be82f733917adcb6386    14cddac7
    f7dfe0d2deab3dedb62832d4648dae7159f7e2080ccec200333a63e2ab3659c4    Atari 2600/1 US A-M/Action Force (USA).a26    9e6fb047ee9fa0a454ca23673ed9693430032dc6    b9f6fa399b8cd386c235983ec45e4355    896446cf
