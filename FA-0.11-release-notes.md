FA 0.11 has the following major drawbacks:
- .arc format isn't supported (support planned for FA 0.12)
- existing archives cannot be modified, only archive creation is supported

Other missing features can be seen from comparison of command/option sets. The remaining sections briefly describe new features in FA'Next compared to FreeArc.

### 32 & 64 bit, Windows and Linux versions
At last!!!

64-bit Windows version also supports CLS DLLs. "foo" compression method tries to load cls64-foo.dll and then cls-foo.dll in 64-bit executable, while in 32-bit executable it tries cls32-foo.dll and then cls-foo.dll.

### Deduplication
With `-dup` option, full-archive deduplication is performed. It works like ZPAQ, but 1) much faster, 2) since archive updating isn't yet implemented, you cannot use it for incremental backups.

to do: describe options

### ZSTD support
FA implements ZSTD 1.1, and provided fa.ini replaces Tornado with ZSTD in -m1/m2 modes.

to do: describe params

### Lua programming
Major new feature of FA is its [Lua programmability](Lua-code).
You can use Lua code to add/change/remove options, execute actions on operation start/finish, on warnings and errors.
including analysis of perfromed operation and option settings. FA automatically executes Lua code in `fa.ini` contained in sections headed with `[Lua code]`.

Half of program options are already implemented by the built-in Lua code,
and you can browse this code in order to learn how to add your own options. 

`--lua-filter` option allows to select files to process with arbitrary Lua predicate, f.e. 
`fa a archive --lua-filter="size>100 and size<1000"` limits operation to files of 101...999 bytes.

### Prefetching
12 years ago FreeArc pioneered reading-ahead technique that significantly improved speed of compression of lots of small files by prefetching them into extra buffers in parallel with compression operation.

Now FA improves this technique by prefetching directly into OS cache. This avoids extra memory copy operation, avoids allocation of extra buffer in application and allows to read-ahead as much data as OS cache can hold. My behcmarks shows that new technique allows FA to outperform fastest NanoZip compression modes in real SSD operation.

Default option setting is equivalent to `--prefetch:1:256mb`, i.e. 1 thread prefetching up to 256 MB. `--prefetch` option without parameters is equivalent to `--prefetch:8:2gb`. Overall, 1 thread is optimal for HDD, 8 threads - for SSD, and lookahead amount should fit into OS cache available during operation. Automatic tuning of this option may be a good application of [Lua programming](#lua-programming).

Prefetching can be disabled with `--prefetch-` option.

### New options
to do: describe new options
