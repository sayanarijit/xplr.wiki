When `xplr` loads, it executes the built-in [init.lua](https://github.com/sayanarijit/xplr/blob/main/src/init.lua) to set the default global values, and then executes `~/.config/xplr/init.lua` (or equivalent if any).

Before executing `~/.config/xplr/init.lua`, xplr exposes a few customizable global Lua tables. They are -

### xplr.config

This is the Lua representation of the [Config](https://docs.rs/xplr/latest/xplr/config/struct.Config.html) object. You can modify this table simply by overwriting it.

For example:

```lua
xplr.config.general.show_hidden = true
```

### xplr.fn

This table is further divided into `xplf.fn.builtin` and `xplr.fn.custom`.

#### xplr.fn.builtin

This is where the built-in Lua functions are defined. You can overwrite these functions but doing so is not recommended and may break things.

#### xplr.fn.custom

This is where you can define your own custom functions.

Example:

In `~/.config/xplr/init.lua`, you can define

```lua

xplr.fn.custom.ask_name = function()
  print("What's your name?")
  return io.read()
end

xplr.fn.custom.greet = function(name)
  return "Hello " .. name .. "!"
end

xplr.fn.custom.ask_name_and_greet = function(app)
  local name = xplr.fn.custom.ask_name()
  local greeting = xplr.fn.custom.greet(name)

  local message = greeting .. " You are inside " .. app.pwd

  return {
    { LogSuccess = message },
    "Refresh"
  }
end
```

As you noticed, the functions can accept any argument and return any result.
However, the last function seems to follow a specific structure.
It receives a [special argument](https://docs.rs/xplr/latest/xplr/app/struct.CallLuaArg.html) and returns a table of [messages](https://docs.rs/xplr/latest/xplr/app/enum.ExternalMsg.html#variants) (the return is optional).
This is because we want to call this function from an [action](https://github.com/sayanarijit/xplr/wiki/Key-Bindings#action).

Let's go ahead and define the action.

```lua
xplr.config.modes.builtin.default.key_bindings.on_key["H"] = {
  help = "greet me",
  messages = {
    { CallLua = "custom.ask_name_and_greet" }
  }
}
```

Now, when we press `H`, when in the default mode, it prompts for an input. When entered, we get a log message that greets us and tells us where we are. Using `:l` we can see all the logs.