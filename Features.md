## Hackable

[`xplr`][xplr] is built with configurability in mind.
So it allows you to perform a vast set of operations and make it behave just the way you want.

You can easily [dump the default configuration][basic setup] or [copy it][config file] into `~/.config/xplr/init.lua` and then tweak it. And next time when you run `xplr`, it will load that configuration.

However, it is recommended that you tweak only the sections you want to customize to keep your config file clean and minimal.

A few things you can do with the [`xplr`][xplr] configuration

### - [Hack the UI](https://github.com/sayanarijit/xplr/wiki/UI)
### - [Hack the key bindings](https://github.com/sayanarijit/xplr/wiki/Key-Bindings)
### - [Hack the pipes](https://github.com/sayanarijit/xplr/wiki/Pipes)
### - [Hack the Lua API](https://github.com/sayanarijit/xplr/wiki/Lua-API)

Once you understand the concept, try these

### [A list of selected hacks](https://github.com/sayanarijit/xplr/wiki/Hacks)


## Fast

Although speed is not the primary concern, [`xplr`][xplr] is already fast enough so that you can take it out for a walk into
your `node_modules` or `/nix/store` any time you want. I currently [measure the most commonly used operations](https://github.com/sayanarijit/xplr/tree/main/benches) and I have seen it improve significantly over time, and it's only the start.

**Tip:** A quick and easy way to optimize UI rendering is reducing the number of columns in the table.

**Note:** If you feel [`xplr`][xplr] is not behaving at its optimal, this is probably because I am waiting for someone to complain. I want to avoid optimizing things I don't need to, because optimization often requires either complexity or feature sacrifice or both.


## Minimalist

[`xplr`][xplr] prefers to stay minimal, both in terms of features and binary size, but just like speed, minimalism isn't as aggressively pursued as configurability. If adding some feature, lines of code, or a dependency allows the users to be a little more productive or allows [`xplr`][xplr] to be a little more configurable, it will be considered. But of-course, the `bulk vs productivity gain per user` balance will also be considered in the decision-making.


## Integration

Being super configurable, [`xplr`][xplr] by design integrates well with other tools. [Try this fzf integration tutorial](https://github.com/sayanarijit/xplr/wiki/Key-Bindings#tutorial-adding-a-new-mode) or [this vim plugin](https://github.com/sayanarijit/xplr.vim) if you are not convinced yet.

## Other features

- [Embedded LuaJIT](https://github.com/sayanarijit/xplr/discussions/183) for portability and extensibility.
- **Switchable recover mode:** Saves you from doing unwanted things when in a hurry.
- **Sane (vim-like) defaults:**
  - Use <kbd>h</kbd>, <kbd>j</kbd>, <kbd>k</kbd>, <kbd>l</kbd> or arrow keys for basic navigation.
  - Go to top using <kbd>g</kbd><kbd>g</kbd>, and bottom using <kbd>G</kbd>.
  - Travel history using <kbd>ctrl-o</kbd> and <kbd>ctrl-i</kbd>.
  - Go to home directory using <kbd>~</kbd>.
  - Enter search mode with <kbd>/</kbd> or <kbd>ctrl-f</kbd>.
  - Go to absolute index (e.g. `4`) using <kbd>4</kbd><kbd>enter</kbd> or <kbd>:</kbd><kbd>4</kbd><kbd>enter</kbd>.
  - Go to relative index (e.g. `4 down`) using <kbd>4</kbd><kbd>down</kbd> or <kbd>:</kbd><kbd>4</kbd><kbd>down</kbd>.
  - Follow symlink using <kbd>g</kbd><kbd>f</kbd>.
  - Open in GUI using <kbd>g</kbd><kbd>x</kbd>.
  - Spawn terminal using <kbd>:</kbd><kbd>!</kbd>.
  - Toggle selection using <kbd>v</kbd> or <kbd>space</kbd>.
  - Toggle select all using <kbd>V</kbd> or <kbd>ctrl-a</kbd>.
  - Clear selections using <kbd>ctrl-u</kbd>.
- **Separate keys for navigation:** navigation keys are separated from the action keys (e.g. file opening action) to avoid mistakes.
- **Always visible panels** to save you brain cycles:
  - Selection list.
  - Help menu.
  - Input & logs.
  - Filter and sort pipeline.
- **Batch creation:** Create multiple files and directories without repeating keys.
- **Batch sort & filter:** Apply filters and sorters in without repeating keys.
- **Custom file properties:** Display custom file properties with custom colors in the table using Lua functions.
- **Input buffer:** Read user input using the built-in input buffer with customizable behavior.
- **Switchable layouts:** Switch layouts dynamically without leaving `xplr`.
- **Saved locations:** Never lose context when traveling back and forth directories.
- **Auto refresh state:** Auto refresh app state when the `$PWD` changes.
- **Manually refresh UI:** Manually refresh UI when other apps mess it up.
- **FIFO-based previews:** Easy to manage FIFO file that can be used to [integrate with previewers](https://github.com/sayanarijit/xplr/pull/229).
- **Different quit options:**
  - Quit with success without an output (<kbd>q</kbd>).
  - Quit with success and the result printed on stdout (<kbd>enter</kbd>).
  - Quit with success and the present working directory printed on stdout (<kbd>:</kbd><kbd>q</kbd><kbd>p</kbd>).
  - Quit with success and the path under focus printed on stdout (<kbd>:</kbd><kbd>q</kbd><kbd>f</kbd>).
  - Quit with success and the selection printed on stdout (<kbd>:</kbd><kbd>q</kbd><kbd>s</kbd>).
  - Quit with failure (<kbd>ctrl-c</kbd>).

#### Next: [Explore the plugins][plugins]

[basic setup]:https://github.com/sayanarijit/xplr/wiki/Quickstart#basic-setup
[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings
[yaml]:https://en.wikipedia.org/wiki/YAML
[plugins]:https://github.com/sayanarijit/xplr/wiki/Plugins
[config file]:https://github.com/sayanarijit/xplr/blob/main/src/init.lua