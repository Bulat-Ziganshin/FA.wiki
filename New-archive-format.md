<ul></ul>WIP describing my current vision of new archive format that may supersede .arc in future versions of FA'Next. Don't yet cover advanced features:
- multi-volume archives
- recovery blocks and volumes
- multi-output compressors (like bcj2)
- interleaved solid blocks (a-la NanoZip)
- incremental/deduplicated archives (a-la zpaq)
- authenticated data

### Local descriptor

<ul></ul>Immediately follows the block it describes, saved in REVERSED byte order. Fields are:
- signature: 4-byte checksum of the next 8 bytes (CRC-32c with "ArC\2" as starting value)
- descriptor checksum (4 bytes)
- block type and two flags (1 byte):
  - inline the described block (see below)
  - no more chain-linked blocks
- bit fields (1 byte):
  - 4/8/16/32-byte block checksum
  - compression algorithm: none/zstd/lzma/custom
  - encryption algorithm: none/aes/custom
  - original blocksize is <128KB and not encoded here
- block checksum
- custom compression algorithm
- custom encryption algorithm
- AES salt/iv/checkcode as raw bytes
- compressed size
- original size
- offset to previous local descriptor (from signature to signature)

Most fields are optional, i.e. custom algorithms are encoded only when corresponding bit fields set to "custom", AES parameters - only for encryption algo == aes (custom encryption algos encode their params inside strings - as usual), original size - only when data are compressed (i.e. compression algo bit field != none) and "blocksize not encoded" flag is unset, offset - only when chain-linking flag is set. There is also special maximem-reduced descriptor form - with the block being inlined. It was optimized for storing small control blocks up to a few hundred bytes.

<ul></ul>If inlining flag is enabled, then descriptor has the greatly reduced form:
- signature: 4-byte checksum of the next 8 bytes (CRC-32c with "ArC\2" as starting value)
- descriptor+block checksum (4 bytes)
- block type and two flags (1 byte)
- block size
- offset to previous local descriptor (from signature to signature)
- block contents (not compressed nor encrypted)

Total descriptor size (plus block size if inlined) should be no more than 4096 bytes and no less than 12 bytes (i.e signature plus 8 bytes it verifies).