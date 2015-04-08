FA reads configuration information only from FA.INI (unlike ARC.EXE that reads all ARC\*.INI files), that should be placed to the same directory as FA executable. FA.INI has exactly the same structure as ARC.INI, plus allows to write Lua code in sections with headings `[Lua code*]`.

FA contains builtin configuration file that you can display with `fa --print-config`. Its `[Lua code]` section provides examples of defining options in Lua.

Any Lua code is executed at the program start and has access to the following resources:

* all built-in Lua functions plus a few functions defined in the builtin config file
* read-write access to values of cmd/arcname/filenames/options as pseudo-fields of structure `command`
* read-write access to values of options defined by the Lua code as the fields of `optvalue` table
* functions that allow to define new options and modify/delete existing ones
* functions that allow to define event handlers executed at program start, end of command execution and so on

## What you can do by Lua code

You can use Lua code for two things:
* define event handlers that will be raised on various events
* define new options or modify/remove existing ones

### Defining event handlers

You can define handlers for the following events (this list can be found in builtin Lua code displayed by `fa --print-config`): ProgramStart ProgramDone CommandStart CommandDone ArchiveStart ArchiveDone Error Warning Option PostOption FileFilter, that are fired at various moments of program execution.

Example of event handler definition:

    onArchiveStart(function ()
      print("Starting processing of "..command.arcname)
    end)


### High-level method of option definition

There are 3 ways to define new option: high-level, mid-level and low-level. Lower levels are more flexible, but less organized. It's recommended to define options at the highest level possible. High-level way to define/modify option is:

    AddOption(name, [priority,] prefixes, description, type, post_handler)

Example: 

    AddOption('min_size', 
              '-smBYTES --min-size=BYTES --SizeMore=BYTES', 
              'minimum filesize to process',
              OPTION_BYTES,  
              function(min_size) AddFileFilter('size>='..min_size) end)

Name is the unique option identifier, any AddOption call using the same name will modify the option instead of defining new one. This way you can modify builtin options defined by the Lua and C++ code.

Priority defines the order of option parsing, see below.

Prefixes are displayed in the program help, and used by option parser