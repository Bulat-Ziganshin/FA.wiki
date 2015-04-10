FA reads configuration information only from FA.INI (unlike ARC.EXE that reads all ARC\*.INI files), that should be placed to the same directory as FA executable. FA.INI has exactly the same structure as ARC.INI, plus allows to write Lua code in sections with headings `[Lua code*]`.

FA contains builtin configuration file that you can display with `fa --print-config`. Its `[Lua code]` section provides [examples](https://github.com/Bulat-Ziganshin/FA/wiki/Builtin-Lua-option-definitions) of options defined with Lua code. In FA 0.11, 9 of 42 options are defined in Lua, including 100-line long `-mc` definition.

* [What you can do with Lua code](#code)  
* [Defining event handlers](#events)  
* [File filtering](#file-filtering)  
* [Handling program options](#options)  
  * [High-level way of option definition](#options-high-level)  
  * [Mid-level way of option definition](#options-mid-level)  
  * [Low-level: handling Option and PostOption events](#options-low-level)  
  * [Parsing order](#options-order)  
  * [Using prefixes for parsing](#options-prefixes)  

<a name="code"/>
## What you can do with Lua code

Lua code provided in config file is executed at the program start, right after executing builtin Lua code, and has access to the following resources:

* all built-in Lua functions plus a few functions defined by the builtin Lua code
* read/write access to values of C++ options as pseudo-fields of the `command` table
* read/write access to values of Lua options as fields of the `optvalue` table

"C++ options" and "Lua options" refer to options defined by C++ and Lua code, respectively.

You can use Lua code to:
* register event handlers that will be raised on various events
* register new options and modify/remove existing ones

I plan to further extend Lua scripting support with:
* handling all the user interaction (UI, logfile) via Lua events
* filename transformation events that can be used to implement -ap/-dp/-ep/...
* Lua events to detect type of file data, sort the files being archived and split them into solid blocks
* provide general archive operation that can add/extract/rename/delete files with multiple source and destination archives and use Lua functions to limit this general operation to the add/update/extract/delete/join ones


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

Each event is handled by calling Lua function with the same name. Built-in definitions of these functions just run all handlers registered with corresponding `onXXX` calls - until one of the handlers returns non-nil result that is then returned to C++ as an result of the entire event. If you will ever need more complex event handling machinery, you can replace builtin definitions with your custom ones:

```lua
-- Replace builtin definiton of ArchiveStart()
function ArchiveStart()
    print("Started processing of "..command.arcname)
    print("Handlers registered with onArchiveStart will not be called")
end
```

<a name="file-filtering"/>
## File filtering

On compression operation, the program scans disk looking for files to compress. On extraction operation (as well as listing and testing), the program scans archive looking for files to extract. In both cases, all the files found (either on disk or in the archive) are checked against handlers registered for the `FileFilter` event - the file will be included in operation only if all handlers returned `true` for that file.

Handler example:
```lua
onFileFilter (function (name, type, size, time, attr)
    return size < 1024
end)
```

As you see, `FileFilter` handler receives information about the file - path-stripped filename, filesize, file creation time, and windows/unix attributes. `FileFilter` event now can filter only files (no directories and so on), so the `type` parameter will always be the same.

There are several ways to define `FileFilter` handler:
* using function as in the example above - this way isn't recommended since it may fail in the future when argument list may be changed
* using string with Lua code representing only the function body: `onFileFilter('return size < 1024')`
* using string with Lua code representing only the returned expression: `onFileFilter('size < 1024')`
* or more efficient: `AddFileFilter('size < 1024')`

If you pass the string to `onFileFilter`, it will be automatically boxed into `return (...)` if it lacks the `return` word. The `AddFileFilter` function accepts only expressions, but it's more efficient - all the expressions registered with this function are combined together to produce just one filter function and that makes the filtering faster.

The builtin `--lua-filter`/`-f` option allows to filter files with Lua code:

    fa a arc "--lua-filter= return size < 1e6"   "-f size>1000"


<a name="options"/>
## Handling program options

Part of options are defined in the C++ code and part in the builtin Lua code. You can define more options using Lua code in the config file. But irrespective of their origin, all options are placed in the single table with entries looking like that:
```lua
{
name: 'autogenerate', 
priority: 0,
prefixes: {'-ag[FORMAT]', '--autogenerate=[FORMAT]'}, 
description: 'append to archive name string generated by strftime',
parser: function(param) ... end,
post_handler: function() ... end
}
```

Table fields has the following meaning:
* `name` is the unique string indentifying the option. Table can't contain several options with the same name, instead attempt to define option with the same name will replace existing definition with the new one. This way you can modify or completely replace builtin options defined by the Lua and C++ code.
* `priority` defines [the order of option parsing](#options-order)
* `prefixes` are 1) displayed in the program help, and 2) used for option parsing, see below
* `description` is only displayed in the program help 
* `parser` is called to recognize the option data
* `post_handler` is called after processing all options in the command line and expected to perform actual work requested by the option

If you know the option name, you can:
* modify the textual part of option definition by calling `AddOption(name, [priority,] prefixes, description)`. `Priority` may be omitted and defaults to 0.
* remove the option by calling `RemoveOption(name)`

Here you can find [names of C++ options](https://github.com/Bulat-Ziganshin/FA/wiki/Builtin-CPP-option-definitions) and  [names of builtin Lua options](https://github.com/Bulat-Ziganshin/FA/wiki/Builtin-Lua-option-definitions).


<a name="options-high-level"/>
### High-level way of option definition

There are 3 ways to define new option: high-level, mid-level and low-level. Lower levels are more flexible, but less organized. It's recommended to define options at the highest level possible. High-level way to define/modify option is implemented by the function call:

    AddOption(name, [priority,] prefixes, description, type, post_handler)

Example: 

```lua
AddOption('min_size', 
          '-smBYTES --min-size=BYTES --SizeMore=BYTES', 
          'minimum filesize to process',
          OPTION_BYTES,  
          function(min_size) AddFileFilter('size>='..min_size) end)
```

Option `type` should be one of the following constants:
* OPTION_BOOL - assigns `true` value to the option, parsing fails if any extra chars are passed after the option prefix
* OPTION_STRING/OPTION_LIST - accepts any string
* OPTION_NUMBER - parses parameter as floating-point number, i.e. `1.5e6` is valid value
* OPTION_POWER, OPTION_BYTES, OPTION_KILOBYTES, OPTION_MEGABYTES, OPTION_GIGABYTES and so on - parameter is parsed as size in bytes. It allows any floating-point number, optionally followed by any of ^, b, k, kb, m, mb... The suffix defines interpretation of the numeric part (`N^` means `pow(2,N)`). When suffix is omitted, it's determined from the option `type`

`Type` defines the values that option may have. Parsed option value assigned to `optvalue[name]`. If option type is OPTION_LIST, this variable will contain list of all option values, otherwise it will contain the single boolean/string/number representing the last option value. If option wasn't encountered in the command, `optvalue[name]` will remain `nil`.

Post-processing handler is the function called after processing all input options, and only if this specific option was encountered in the command. The option value `optvalue[name]` is passed to the handler. If post-processing failed, the handler should return string describing the error.


<a name="options-mid-level"/>
### Mid-level way of option definition

Mid-level way to define/modify option is implemented by the function call:

    AddOption(name, [priority,] prefixes, description, parser, post_handler)

The following definition is equivalent to the high-level one in the previous section: 

```lua
AddOption('min_size', 
          '-smBYTES --min-size=BYTES --SizeMore=BYTES', 
          'minimum filesize to process',

          function(param)
              local size = parse_mem(param,'b')
              if size then
                  optvalue.min_size = size
              else
                  return 'cannot parse "'..param..'" as size'
              end
          end,

          function() 
              if optvalue.min_size then
                  AddFileFilter('size>=' .. optvalue.min_size) 
              end
          end)
```

Differences:
* High-level method automatically generates the parser function that checks option value correctness according to the `type`, then either assigns parsed value to `optvalue[name]` or returns error message. On mid-level, you should implement it yourself and it's recommended to save option value to the same `optvalue[name]` variable. OTOH, you get full control of the option parsing, and mid-level approach is recommended for options that require more specific value checks or custom error messages.
* Post-processing handler is called anyway and doesn't have a parameter. It's your duty to extract option value from the global variable where you have stored it, and check that this value isn't empty.

So, high-level method is just a thin wrapper around mid-level one, adding above-mentioned features.


<a name="options-low-level"/>
## Low-level: handling Option and PostOption events

The low-level way to define options is to handle `Option` and `PostOption` events directly. Going this way, you need first to add bare option description to the table:

```lua
AddOption('min_size', 
          '-smBYTES --min-size=BYTES --SizeMore=BYTES', 
          'minimum filesize to process')
```

It lacks event handlers and therefore will be used only for the help screen. Then we are going to register `Option` and `PostOption` event handlers:

```lua
onOption (function (option)
    local param = option:start_with('-sm') or start_with(option,'--min-size=') or option:start_with('--SizeMore=')
    if param then
        local size = parse_mem(param,'b')
        if size then
            optvalue.min_size = size
            return 1
        end
    end
end)

onPostOption(function()
    if optvalue.min_size then
        AddFileFilter('size>=' .. optvalue.min_size) 
    end
end)
```

`Option` handler will be called for each option in the command, so it's your duty to filter out options by the prefix. For this task, the `start_with` function/method is provided that returns remainder of the string if it has given prefix, and `nil` otherwise. The gandler should return 1 if option is successfully consumed, and `nil` otherwise. There is no way to return error message.

`PostOption` event handlers are called at the same time and has the same parameters (none) as post-processing handlers associated to the options.

The main drawback of low-level option handling is that option description, parser and post-processing handler are no more assocaited with each other. The `RemoveOption` call will remove only the option description, but cannot deactivate the event handlers. The `Option` handler will be called at unspecified moment and should manually ensure correct parsing of overloaded options instead of relying on the [parsing order](#options-order). And it cannot return an error message. That's why I don't recommend to use this way, especially in publicly-shared code.


<a name="options-order"/>
## Parsing order

Some options are overloaded, providing more than one parsing for the same option string. This overloading is resolved by checking all option parsers in the predefined order - the first parser that succeeds "steals" the option. If no parser accepted the option, the program displays error messages from them all:

```
C:\>fa a arc -sla

  ERROR! Failed parsing of "-sla" in the command line:
    as '-slBYTES' option: cannot parse "a" as size
    as '-sGROUPING' option: cannot parse "la" as file grouping specification
```

Options are sorted by the priority (higher priorities first) and then by the length of short prefix, i.e. prefix started with single '-' (longer prefixes first). Sorting by short prefixes ensures that most specific prefixes will be tried first (long prefixes i.e. those started with '--' are usually don't overlap, in particular because they usually include '=' at the end). And a few cases when the "short prefix rule" doesn't work, you can solve with priorities. It's recommended to assign priorities that are multiply of 100 in order to keep space for insertion in-between.

The following example demonstrates options sorted according to this rule (only priority and prefixes fields are shown):
```lua
{ 100, '-ab[SIZE]'}
{   0, '-abc[SIZE]  --x=SIZE'}
{   0, '-ab[SIZE]   --xy=SIZE'}
{   0, '-a[SIZE]    --xyz=SIZE'}
{   0, '            --xyzt=SIZE'}
{-100, '-ab[SIZE]'}
```


<a name="options-prefixes"/>
### Using prefixes for parsing










### scratchpad...

The program stripes description part of prefix that may include only capital letters and brackets (f.e. "-ag[FORMAT]" -> "-ag") and 

* Name is the unique option identifier, any AddOption call using the same name will modify existing option instead of defining a new one. This way you can modify builtin options defined by the Lua and C++ code.
* Priority defines the order of option parsing and may be omitted, see below.
* Prefixes are displayed in the program help, and used by the option parser. The parser drops the capital letters and brackets from the prefixes, so for 'min_size' option it handles prefixes -sm, --min-size= and --SizeMore=. It checks if option being parsed is started from one of these prefixes, and in this case processes the remaining option text with parser defined by the option type.