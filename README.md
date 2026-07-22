# cryptogotchi-fw

Signed OTA firmware releases for the cryptogotchi. Binaries only — each
release carries `cryptogotchi.signed.bin` (ECDSA-P256 signed image; the
device verifies the signature and version before installing) and
`cryptogotchi.signed.bin.ver` (plain-integer version manifest).

Devices pull from `releases/latest/download/`.
