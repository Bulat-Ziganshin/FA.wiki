FA reads configuration information only from FA.INI (unlike ARC.EXE that reads all ARC\*.INI files), that should be placed to the same directory as FA executable. FA.INI has exactly the same structure as ARC.INI, plus allows to write Lua code in sections with headings `[Lua code*]`.

FA contains builtin configuration file that you can display with `fa --print-config`. Its `[Lua code]` section provides examples of defining options in Lua.

* [What you can do with Lua code](#code)  
* [Defining event handlers](#events)  
* [Manipulating program options](#options)  
  * [High-level way of option definition](#options-high)  


<a name="code"/>
## What you can do with Lua code

Lua code provided in config file is executed at the program start, right after executing builtin Lua code, and has access to the following resources:

* all built-in Lua functions plus a few functions defined by the builtin Lua code
* read/write access to values of C++ options as pseudo-fields of the `command` table
* read/write access to values of Lua options as fields of the `optvalue` table

"C++ options" and "Lua options" refer to options defined by C++ and Lua code, respectively.

You can use Lua code to:
* define event handlers that will be raised on various events
* define new options and modify existing ones by calling `AddOption`
* remove options by executing `RemoveOption(name)`

Pseudo-fields of the `command` table:
* cmd - command name (a,add,x...)
* arcname - archive name as specified at the command line
* filenames - filenames specified in the command line (contents of listfiles is substituted instead of `@listfile` items)
* cgroups+cmethod - group names and their compression methods; for example `-m1` mode generates `cgroups={'','$compressed'}` and `cmethod={'rep:96mb:256:c256+4x4:tor:3:8mb', 'rep:96mb:256:c256'}`. You can modify these variables to change the compression method
* other fields holding values of corresponding options: config_env, config_file, dedup, num_threads, io_threads, num_buffers, ratio, cache_size, buffer_size, chunk_size, min_chunk, logfile, workdir, diskpath, sort_order, group_file, recursive, answer_yes, overwrite, test, keep_broken, dirs, no_dirs, no_warnings, no_read, no_write, no_data, no_dir, no_check, print_config, profiler


<a name="events"/>
## Registering event handlers

Example of event handler registration:

```lua
onArchiveStart(function ()
    print("Started processing of "..command.arcname)
end)
```

You can register handlers for the following events:
* ProgramStart/ProgramDone - fired once at the start and end of program execution
* CommandStart/CommandDone - fired for each command executed
* ArchiveStart/ArchiveDone - fired for each archive processed
* Option/PostOption - implements low-level option processing (see below)
* FileFilter - low-level interface for filtering files to process
* Error and Warning - fired when program encounters error or should produce a warning. Not implemented yet.

Each event is handled by calling Lua function with the same name. Built-in definitions of these functions just run all the handlers registered with corresponding onXXX calls. But if you need more complex event handling machinery, you can replace builtin definition with your custom one:

```lua
-- Replace builtin definiton of ArchiveStart()
function ArchiveStart()
    print("Started processing of "..command.arcname)
    print("Handlers registered with onArchiveStart will not be called")
end
```

<a name="options"/>
## Manipulating program options




<a name="options-high"/>
### High-level way of option definition

There are 3 ways to define new option: high-level, mid-level and low-level. Lower levels are more flexible, but less organized. It's recommended to define options at the highest level possible. High-level way to define/modify option is implemented by function call:

    AddOption(name, [priority,] prefixes, description, type, post_handler)

Example: 

```lua
AddOption('min_size', 
          '-smBYTES --min-size=BYTES --SizeMore=BYTES', 
          'minimum filesize to process',
          OPTION_BYTES,  
          function(min_size) AddFileFilter('size>='..min_size) end)
```

Options parameters description:
* Name is the unique option identifier, any AddOption call using the same name will modify existing option instead of defining a new one. This way you can modify builtin options defined by the Lua and C++ code.
* Priority defines the order of option parsing and may be omitted, see below.
* Prefixes are displayed in the program help, and used by the option parser. The parser drops the capital letters and brackets from the prefixes, so for 'min_size' option it handles prefixes -sm, --min-size= and --SizeMore=. It checks if option being parsed is started from one of these prefixes, and in this case processes the remaining option text with parser defined by the option type.
* Description is used only for the program help. 
* Type defines the values that option may have. Parsed option value assigned to `optvalue[name]`. If option type is OPTION_LIST, this variable will contain list of all option values, otherwise it will contain the single string/number/boolean representing the last option value.
* Post-processing handler is the function called after processing all input options, and only if this specific option was parsed. The option value (list of strings, string, number or `true`) is passed to the handler. If post-processing failed, the handler should return string describing the error.

Option type may be one of the following:
* OPTION_BOOL - assigns `true` value to the option, parsing fails if any extra chars are passed after the option prefix
* OPTION_STRING/OPTION_LIST - accepts any strings, OPTION_STRING assigns last passed string to the option, while OPTION_LIST builds list of all passed strings
* OPTION_NUMBER - parses parameter as floating-point number, i.e. `1.5e6` is valid value
* OPTION_POWER, OPTION_BYTES, OPTION_KILOBYTES, OPTION_MEGABYTES, OPTION_GIGABYTES and so on - parameter is parsed as size in bytes. It allows any floating-point number, optionally followed by any of ^, b, k, kb, m, mb... The suffix defines interpretation of the numeric part (`N^` means `pow(2,N)`). When suffix is omitted, it's determined from the option type