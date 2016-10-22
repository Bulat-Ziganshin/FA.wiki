My thoughts about possible new FreeArc archive format are ambivalent. OTOH, i know how existing format can be improved. OTOH, existing fromat serves well enough, so there is no real reasons to replace it except for passion to perfectness. So, my current plan is to start replacement from modes that are anyway unsupported by old FreeArc (such as deduplication), and use it for all archives only much later when most users will already upgrade to newer FreeArc versions. That follows isn't yet description of new format, but a collection of notes about its various aspects.

### No HEADER and FOOTER blocks

Existing archive format looks pretty complex. Header block, its descriptor, directory block, another descriptor, footer block and one more descriptor - six blocks is a minimum for any archive. This complicates archive creation and extraction code, and increases size of tiny archives. And to make things even worser, compression method is stored everywhere - the same string "storing" stored 5-6 times even in smallest archive! As result, smallest FreeArc archive is 1.5-2 times larger than 7z/rar ones.

Yet another point is that 10 years ago I expected FreeArc archives containing multiple directory blocks in order to minimize memory overhead in decompression. In practice, this feature of archive format remained unrequested and economical decompression mode was implemented only by Unarc. Moreover, FA'Next reduced this memory overhead, so now one can open archive with million of files using ~50 MB of memory. This makes the concept of footer block, containing list of all directory blocks, pretty useless.

Taking that all into account, I want to drop header/footer blocks and use only directory blocks instead, with expectation that archives, with very rare exception, will contatin only one directory block. This makes the directory block more universal, capable to hold fields from both old directory block and old footer block. Header block is considered useless and replaced by a lone FreeArc signature prior to any data blocks.

Local descriptor blocks are still required for the same purposes as before - they carry information necessary to decompress/decrypt corresponding control block, and they carry signature so they can be found even in badly broken archive.

Instead of storing all control block descriptors in the footer block, we chain-link all control blocks via their local descriptors. So, archive open operation now should start with decoding of local descriptor at the end of archive, then continue with decoding control block it describes and simultaneously decoding previous local descriptor (if any), pointed by the current one. This means that control blocks may be read only successively, so archives with many control blocks may need to store their descriptors in the last directory block, but implementation of such feature can be postponed for a long time.

So, archive will start with FreeArc signature, then one or more solid block, then directory block and its local descriptor. And that's all - for most of archives. The single directory block will contain all the archive metainformation.


### Structure of control blocks

Each contol block carries some set of fields - predefined by the archive format or self-decribing custom ones. Existing FreeArc format has two errors - first, all predefined fields are mandatory. This means that old fields can't be dropped in favor on new ones. For example, FreeArc includes per-file CRC-32 field and even new program version, employing better hashing algorithm, should include CRC-32 for every file.

The second error is support of self-decribing custom fields. It was included in initial archive fromat and was supported by earlier FreeArc versions. Each field started with variable-length signature and size sub-fields, allowing programs to use only fields they recognize and skip the rest. This is almost perfect extensible scheme, the problem is that there were no 3rd-party programs making their own FreeArc archives. And for archive format developed by a single organization, there is much simpler and less redundant approach - as new features are added to archive, corrresponding control block is just extended with new fields. Since decoder knows the decompressed size of control block, it can avoid attempts to read fields beyond the end of block. Finally, I dropped custom field support from decoder, replacing it with adding new fields to the end of block. But this scheme will fail for mandatory fields, i.e when archive shouldn't be updated/extracted/listed by versions not supporting this field.

Each field presence/type should be indicated by bit field. These bit fields are gathered together at the beginning of block. When new fields support is added, corresponding presence/type bit fields should be added in the free space. If there are many new fields added, we may also add some shortcut indicating that all new fields are enabled (probably it will be useful only for initial field set).


### Local descriptor format

Now we can talk about the local descriptor format. 