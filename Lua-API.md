This section has moved to https://arijitbasu.in/xplr/en/message.html#lua-function-calls


A list of handy utility functions
---------------------------------

Here's a list of handy utility functions that might be useful when you are using the Lua API. You can either just copy-paste these functions in your `~/.config/xplr/init.lua`, or create a utility module and `require()` it, or maybe extend it, create a plugin and share with the world.

```lua
-------- Function equivalent to basename in POSIX systems
xplr.fn.custom.basename = function(path)
  return string.gsub(path, "(.*/)(.*)", "%2")
end

-------- Function equivalent to dirname in POSIX systems
xplr.fn.custom.dirname = function(path)
  if str:match(".-/.-") then
    local name = string.gsub(path, "(.*/)(.*)", "%1")
    return name
  else
    return ''
  end
end

-------- Shell escape. See https://github.com/ncopa/lua-shell
xplr.fn.custom.shell_escape = function(args)
  local ret = {}
  for _,a in pairs(args) do
    local s = tostring(a)
    if s:match("[^A-Za-z0-9_/:=-]") then
      s = "'"..s:gsub("'", "'\\''").."'"
    end
    table.insert(ret,s)
  end
  return table.concat(ret, " ")
end

-------- Shell run. See https://github.com/ncopa/lua-shell
xplr.fn.custom.shell_run = function(args)
  local h = io.popen(xplr.fn.builtin.shell_escape(args))
  local outstr = h:read("*a")
  return h:close(), outstr
end

-------- Shell execute. See https://github.com/ncopa/lua-shell
xplr.fn.custom.shell_execute = function(args)
  return os.execute(xplr.fn.builtin.shell_escape(args))
end
```

[**add more**](https://github.com/sayanarijit/xplr/discussions/183)

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)