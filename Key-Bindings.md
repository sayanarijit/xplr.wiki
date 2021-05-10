## Introduction

### Key bindings

A `key binding` consists of the following information

Field         | type                      | Purpose
------------- | ------------------------- | --------
remaps        | dict                      | Mapping of one key to another key
on_key        | dict                      | A map of keyboard inputs and [actions][action].
on_alphabet   | nullable [action][action] | An action to perform if the keyboard input is an alphabet and is not mapped via the `on_key` field.
on_number     | nullable [action][action] | An action to perform if the keyboard input is a number and is not mapped via the `on_key` field.
on_special_character | nullable [action][action] | An action to perform if the keyboard input is a special character and is not mapped via the `on_key` field.
default       | nullable [action][action] | Default action to perform in case of a keyboard input not mapped via any of `on_key`, `on_alphabet`, `on_number` and `on_special_character`.

### Action

An `action` contains the following information

Field         | type                  | Purpose
------------- | --------------------- | --------
help          | nullable string       | Description of what it does. If unspecified, it will be excluded from the help menu. 
messages      | list                  | A list of [message](messages) to pass.


### Mode

A `mode` contains the following information:

Field         | type                  | Purpose
------------- | --------------------- | --------
name          | str                   | Name of the mode.
help          | nullable str          | Help menu to display. If unspecified, it will be auto generated.
extra_help    | nullable str          | Extra help menu to display with the auto generated help menu.
key_bindings  | [key bindings](#key-bindings)       | The key bindings for the mode.

---------

## The default

The default key binding is inspired by [`vim`][vim] and slightly overlaps with [`nnn`][nnn], and it's supposed to be customized as per user requirements.

Like [`vim`][vim], [`xplr`][xplr] is a modal file explorer. The default [mode][mode] is called `default`. There are other builtin modes like `number`, `create`, `delete` etc.

When you press `?` in `default` [mode][mode], you can see the list of modes and the key mappings for each mode.

Example:

### default

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 .               |                           | show hidden
 :               |                           | action
 ?               |                           | global help menu
 D               |                           | disk usage
 F               |                           | search with preview
 G               |                           | go to bottom
 O               |                           | organize files
 P               |                           | paste.rs
 Q               |                           | send/receive via QR
 R               |                           | batch rename
 S               |                           | serve $PWD
 `               |                           | go to bookmark
 ctrl-a          | V                         | select/unselect all
 ctrl-c          |                           | terminate
 ctrl-f          | /                         | search
 ctrl-h          |                           | history
 ctrl-i          | tab                       | next visited path
 ctrl-n          |                           | new session
 ctrl-o          |                           | last visited path
 ctrl-r          |                           | refresh screen
 ctrl-u          |                           | clear selection
 ctrl-w          |                           | switch layout
 d               |                           | delete
 down            | j                         | down
 enter           |                           | quit with result
 f               |                           | filter
 g               |                           | go to
 left            | h                         | back
 m               |                           | bookmark
 p               |                           | paste
 q               |                           | quit
 r               |                           | rename
 right           | l                         | enter
 s               |                           | sort
 space           | v                         | toggle selection
 up              | k                         | up
 y               |                           | copy
 ~               |                           | go home
 [0-9]           |                           | input

### filter

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 R               |                           | relative does not contain
 backspace       |                           | remove last filter
 ctrl-c          |                           | terminate
 ctrl-r          |                           | reset filters
 ctrl-u          |                           | clear filters
 enter           |                           | done
 r               |                           | relative does contain


### number

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 down            | j                         | to down
 enter           |                           | to index
 esc             |                           | cancel
 up              | k                         | to up
 [0-9]           |                           | input


### go to

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 ctrl-c          |                           | terminate
 esc             |                           | cancel
 f               |                           | follow symlink
 g               |                           | top
 x               |                           | open in gui

### search

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 down            | j                         | down
 enter           |                           | focus
 left            | h                         | back
 right           | l                         | enter
 tab             |                           | toggle selection
 up              | k                         | up


### selection ops

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 c               |                           | copy here
 ctrl-c          |                           | terminate
 esc             |                           | cancel
 m               |                           | move here


### action to

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 !               |                           | shell
 c               |                           | create
 ctrl-c          |                           | terminate
 e               |                           | open in editor
 esc             |                           | cancel
 l               |                           | logs
 s               |                           | selection operations
 [0-9]           |                           | go to index


### create

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 ctrl-c          |                           | terminate
 d               |                           | create directory
 esc             |                           | cancel
 f               |                           | create file


### create file

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 enter           |                           | create file
 esc             |                           | cancel


### create directory

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 enter           |                           | create directory
 esc             |                           | cancel


### rename

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 enter           |                           | rename
 esc             |                           | cancel


### delete

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 D               |                           | force delete
 ctrl-c          |                           | terminate
 d               |                           | delete
 esc             |                           | cancel


### sort

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 !               |                           | reverse sorters
 E               |                           | by canonical extension reverse
 M               |                           | by canonical mime essence reverse
 N               |                           | by node type reverse
 R               |                           | by relative path reverse
 S               |                           | by size reverse
 backspace       |                           | remove last sorter
 ctrl-c          |                           | terminate
 ctrl-r          |                           | reset sorters
 ctrl-u          |                           | clear sorters
 e               |                           | by canonical extension
 enter           |                           | done
 m               |                           | by canonical mime essence
 n               |                           | by node type
 r               |                           | by relative path
 s               |                           | by size


### filter

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 R               |                           | relative does not contain
 backspace       |                           | remove last filter
 ctrl-c          |                           | terminate
 ctrl-r          |                           | reset filters
 ctrl-u          |                           | clear filters
 enter           |                           | done
 r               |                           | relative does contain

### relative path does contain

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 enter           |                           | apply filter
 esc             |                           | cancel


### relative path does not contain

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 backspace       |                           | remove last character
 ctrl-c          |                           | terminate
 ctrl-u          |                           | remove line
 ctrl-w          |                           | remove last word
 enter           |                           | apply filter
 esc             |                           | cancel


### switch layout

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 1               |                           | default
 2               |                           | no help menu
 3               |                           | no selection panel
 4               |                           | no help or selection
 ctrl-c          |                           | terminate
 esc             |                           | cancel


### paste.rs

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 d               |                           | search and delete
 esc             |                           | cancel
 l               |                           | list
 o               |                           | search and open
 p               |                           | paste



### copy

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 esc             |                           | cancel
 y               |                           | copy focused file


### f2

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 B               |                           | org books
 I               |                           | org images
 M               |                           | org music
 U               |                           | undo
 b               |                           | dry run org books
 esc             |                           | cancel
 i               |                           | dry run org images
 m               |                           | dry run org music
 u               |                           | dry run undo


### qrcp

 key             | remaps                    | action
 --------------- | ------------------------- | ------
 esc             |                           | cancel
 r               |                           | receive
 s               |                           | send





## Tutorial: Adding a new mode

Assuming [xplr is installed and setup][getting started], let's add our own [mode][mode] to integrate [`xplr`][xplr] with [`fzf`][fzf]. We'll call it `fzxplr` mode.

First, add a custom mode in your config file called `fzxplr`.

Then, map the key `F` to an action that will call [`fzf`][fzf] to search and focus on a file or enter into a directory.

```yaml
modes:
  custom:
    fzxplr:
      name: fzxplr
      key_bindings:
        remaps:
          /: F  # Remap "/" to "F"
        on_key:
          F:
            help: search
            messages:
              - BashExec: |
                  PTH=$(cat "${XPLR_PIPE_DIRECTORY_NODES_OUT:?}" | awk -F/ '{print $NF}' | fzf)
                  if [ -d "$PTH" ]; then
                    echo "ChangeDirectory: ${PWD:?}/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  elif [ -f "$PTH" ]; then
                    echo "FocusPath: ${PWD:?}/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
              - SwitchModeBuiltin: default
        default:
          messages:
            - SwitchModeBuiltin: default
```
As you can see, the key `F` in mode `fzxplr` (the name can be anything) executes a script in `bash`.
`BashExec`, `SwitchModeBuiltin`, `ChangeDirectory` and `FocusPath` are [messages][messages], `$XPLR_PIPE_DIRECTORY_NODES_OUT` and `$XPLR_PIPE_MSG_IN` are  [environment variables][environment variables] exported by [`xplr`][xplr] before running the command.

Now that we have our new mode ready, let's add an entry point to this mode via the `default` mode.

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          F:
            help: fzf mode
            messages:
              - SwitchModeCustom: fzxplr
```

Now let's try out the new [`xplr`][xplr]-[`fzf`][fzf] integration.

[![xplr-fzf.gif](https://s3.gifyu.com/images/xplr-fzf.gif)](https://gifyu.com/image/tW86)


#### [Find more hacks here](https://github.com/sayanarijit/xplr/wiki/Hacks)

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)


[action]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#action
[mode]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#mode
[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[getting started]:https://github.com/sayanarijit/xplr/wiki/Quickstart#basic-setup
[nnn]:https://github.com/jarun/nnn