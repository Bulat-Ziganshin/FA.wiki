This is the Lua startup code as included in FA 0.11. You can find actual version of this code by running `fa --print-config`.

```lua
--[[ **********************************************************************************************************************************
*** Utility functions *****************************************************************************************************************
*************************************************************************************************************************************]]

kb,mb,gb,tb,pb = 1024, 1024^2, 1024^3, 1024^4, 1024^5

function wildcard2pattern(wildcard)
    return '^' .. wildcard:gsub('%p','%%%0'):gsub('%%%*','.*'):gsub('%%%?','.') .. '$'
end

function start_with(str,...)
    for _, substr in ipairs{...} do
        if str:sub(1,#substr) == substr then
            return str:sub(1+#substr)
        end
    end
end
string.start_with = start_with

function in_list(str,list,delim)
    delim = delim or ','
    return string.find (delim..list..delim, delim..str..delim, 1, true)
end
string.in_list = in_list

function table.map(xs,f)
    local result = {}
    for _,x in ipairs(xs) do
      table.insert (result, f(x))
    end
    return result
end

function split(str,sep)
    local t = {}
    for word in str:gmatch('([^'..sep..']+)') do
        table.insert(t,word)
    end
    return t
end
string.split = split


--[[ **********************************************************************************************************************************
*** Handling compression method strings ***********************************************************************************************
*************************************************************************************************************************************]]
function split_method(method)
    return split(method,'+')
end

function join_method(compressors)
     return table.concat(compressors,'+')
end

function split_compressor(compressor)
    return split(compressor,':')
end

function join_compressor(params)
     return table.concat(params,':')
end

function get_compressor_name(compressor)
    return split_compressor(compressor)[1]
end

for name in string.gmatch('GetCompressionMem GetMinCompressionMem GetDecompressionMem GetMinDecompressionMem GetDictionary GetBlockSize GetAlgoMem GetMaxCompressedSize', '%S+') do
    _G[name] = function(method,param) return CompressionService(method, name, param or 0) end
end
for name in string.gmatch('SetDictionary SetBlockSize SetCompressionMem SetDecompressionMem SetMinDecompressionMem', '%S+') do
    _G[name] = function(method,param) return CompressionModify(method,name,param) end
end

STORING              = "storing"
FAKE_COMPRESSION     = "fake"
CRC_ONLY_COMPRESSION = "crc"


--[[ **********************************************************************************************************************************
*** Event handling machinery **********************************************************************************************************
*************************************************************************************************************************************]]
for cmd in string.gmatch('ProgramStart ProgramDone CommandStart CommandDone ArchiveStart ArchiveDone Error Warning Option PostOption FileFilter', '%S+') do
    local tabname = 'on'..cmd..'Handlers'

    local function addEventHandler(handler)
        if type(handler)=='string' then
            print(handler)
            handler,errmsg = load('local string_match, start_with, bnot, bor, bxor, band, btest = string.match, start_with, bit32.bnot, bit32.bor, bit32.bxor, bit32.band, bit32.btest; return ('..handler..')')
            if handler   then handler = handler()   else print(errmsg) end
        end
        table.insert (_G[tabname], handler)
    end

    local function runEventHandlers(...)
        for _,handler in ipairs(_G[tabname]) do
            result = handler(...)
            if result then return result end
        end
    end

    _G[tabname] = _G[tabname] or {}
    _G['on'..cmd] = addEventHandler
    _G[cmd] = runEventHandlers
end

function PostOption(...)
    for _,handler in ipairs(onPostOptionHandlers) do
        result = handler(...)
        if result then return result end
    end
    if #ExprFileFilters > 0 then
        onFileFilter ('function (name, type, size, time, attr); return ('..table.concat(ExprFileFilters,') and (')..'); end')
    end
end
function AddFileFilter(filter)
    table.insert (ExprFileFilters, filter)
end
ExprFileFilters = ExprFileFilters or {}

function FileFilter(...)
    for _,handler in ipairs(onFileFilterHandlers) do
        result = handler(...)
        if not result then return result end
    end
    return true
end

function noFileFilters()
    return #onFileFilterHandlers==0
end


--[[ **********************************************************************************************************************************
*** Option parsing machinery **********************************************************************************************************
*************************************************************************************************************************************]]
optvalue = optvalue or {}

function parse_num(str)
    str = str:gsub("[',]", '')
    return tonumber(str)
end

function parse_mem(str,spec)
    spec = spec or 'b'
    if str:sub(-1) == 'b' then
        str = str:sub(1,-2)
        spec = 'b'
    end
    local last_char = str:sub(-1)
    if string.find(MEM_SUFFIXES,last_char,1,true) then
        str = str:sub(1,-2)
        spec = last_char
    end
    local n = parse_num(str)
    if n then
        if spec=='^' then
            n = 2^n
        else
            local pos = string.find(MEM_SUFFIXES,spec,1,true)
            if pos  then n = n*(1024^pos) end
        end
    end
    return n
end
MEM_SUFFIXES = 'kmgtpezy^'

function try_parse_num(name,str)
    local n = parse_num(str)
    if n then
        optvalue[name] = n
    else
        return 'cannot parse "'..str..'" as number'
    end
end

function try_parse_mem(name,str,spec)
    local size = parse_mem(str,spec)
    if size then
        optvalue[name] = size
    else
        return 'cannot parse "'..str..'" as size'
    end
end

function try_parse_bool(name,str)
    if str=='' then
        optvalue[name] = true
    else
        return 'extra text "'..str..'" in the option that doesn\'t take any parameters'
    end
end

OPTION_BYTES     = 'b'
OPTION_KILOBYTES = 'k'
OPTION_MEGABYTES = 'm'
OPTION_GIGABYTES = 'g'
OPTION_TERABYTES = 't'
OPTION_PETABYTES = 'p'
OPTION_POWER     = '^'
OPTION_NUMBER    = '%'
OPTION_STRING    = '$'
OPTION_LIST      = '*'
OPTION_BOOL      = '?'

function AddOption(...)
    local option = {...}
    if type(option[2]) ~= "number" then
        table.insert(option,2,0)
    end
    local name, priority, texts, help, parser, post_parser = table.unpack(option)
    if type(parser) == "string" then
        local spec = parser
        if string.find (MEM_SUFFIXES..'b', spec, 1, true)  then  parser = function(param);  return try_parse_mem(name,param,spec);  end
        elseif spec==OPTION_NUMBER                         then  parser = function(param);  return try_parse_num(name,param);       end
        elseif spec==OPTION_STRING                         then  parser = function(param);  optvalue[name] = param;                 end
        elseif spec==OPTION_LIST                           then  parser = function(param);  optvalue[name] = optvalue[name] or {};  table.insert(optvalue[name], param);  end
        elseif spec==OPTION_BOOL                           then  parser = function(param);  return try_parse_bool(name,param);      end
        else print ('Invalid option type: "'..spec..'"')
        end
        if post_parser then
            local orig_post_parser = post_parser
            post_parser = function();  if optvalue[name]  then return orig_post_parser(optvalue[name]) end end
        end
    end
    ModifyOption(name, priority, texts, help, parser, post_parser)
end

function AddOptions(options)
    for _,option in ipairs(options) do
        AddOption(table.unpack(option))
    end
end

function RemoveOption(name)
    ModifyOption(name, 0, '', '')
end
```