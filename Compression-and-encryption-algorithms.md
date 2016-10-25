MM algo detects and preprocesses "multimedia" data  i.e. raw (uncompressed) audio and bitmap data, such as WAV and BMP file formats. It can apply only one method to entire solid block, so this method probably should be used with solid compression disabled. Parameters:
- d# - detection speed mode (1 - fastest, 9 - most accurate)
- s  - skip WAV header detection
- f  - floating-point data format
- c# - channels count
- w# - word size, in bits (8/16)
- o# - offset of MM data in file (=header size)
- r# - reorder data. -r1 - reorder bytes, -r2 - reorder words (unfinished!)
- c\*w - use c channels w bits each (example: 3*8)
- o+c\*w - use c channels w bits each starting from offset o
