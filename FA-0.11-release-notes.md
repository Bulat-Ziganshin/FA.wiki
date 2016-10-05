FA 0.11 has the following major drawbacks:
- .arc format isn't supported (support planned for FA 0.12)
- archives cannot be updated, only created from scratch

Other missing features can be seen from comparison of command/option sets. The remaining sections briefly describe new features in FA'Next compared to FreeArc.

### 32 & 64 bit, Windows and Linux versions
At last!!!

64-bit Windows version also supports CLS DLLs. "foo" compression method tries to load cls64-foo.dll and then cls-foo.dll in 64-bit executable, while in 32-bit executable it tries cls32-foo.dll and then cls-foo.dll.

### Lua programming
Major new feature of FA is its Lua programmability. 
You can use Lua code to add/change/remove options, execute actions on the operation start, on warnings and errors.
including analysis of perfromed operation and option settings.

Half of program options are already implemented by the built-in Lua code,
and you can see this code in order to learn how to program your own options. 

"--filter" option allows to select files to process by arbitrary predicate written in Lua.

### ZSTD support
FA implements ZSTD 1.1, and provided fa.ini replaces Tornado with ZSTD in -m1/m2 modes.