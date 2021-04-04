## Introduction

A `key binding` consists of the following information

Field         | type                      | Purpose
------------- | ------------------------- | --------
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
key_bindings  | dict                  | map of key and [action][action].

---------

## The default

The default key binding is inspired by [`vim`][vim] and slightly overlaps with [`nnn`][nnn], and it's supposed to be customized as per user requirements.

Like [`vim`][vim], [`xplr`][xplr] is a modal file explorer. The default [mode][mode] is called `default`. There are other modes like `number`, `create`, `delete` etc.

When you press `?` in `default` [mode][mode], you can see the list of modes and the key mappings for each mode.

Example:

### default

 key             | action
 --------------- | ------
 .               | show hidden
 :               | action
 ?               | global help menu
 G               | go to bottom
 ctrl-c          | cancel & quit [q|esc]
 ctrl-f          | search [/]
 d               | delete
 down            | down [j]
 enter           | quit with result
 g               | go to
 left            | back [h]
 r               | rename
 right           | enter [l]
 space           | toggle selection [v]
 up              | up [k]
 [0-9]           | input


### create

 key             | action
 --------------- | ------
 ctrl-c          | cancel & quit
 d               | create directory
 esc             | cancel
 f               | create file


### create directory

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 enter           | create directory
 esc             | cancel


### selection ops

 key             | action
 --------------- | ------
 c               | copy here
 ctrl-c          | cancel & quit
 m               | move here


### delete

 key             | action
 --------------- | ------
 D               | force delete
 ctrl-c          | cancel & quit
 d               | delete


### go to

 key             | action
 --------------- | ------
 ctrl-c          | cancel & quit
 g               | top
 x               | open in gui


### rename

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 enter           | rename
 esc             | cancel


### action

 key             | action
 --------------- | ------
 !               | shell
 c               | create
 ctrl-c          | cancel & quit [q]
 l               | logs
 s               | selection operations
 [0-9]           | go to index


### search

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 down            | down
 enter           | focus
 esc             | cancel
 left            | back
 right           | enter
 up              | up


### create file

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 enter           | create file
 esc             | cancel


### number

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 down            | to down [j]
 enter           | to index
 up              | to up [k]
 [0-9]           | input


## Tutorial: Adding a new mode

Assuming [xplr is installed and setup][getting started], let's add our own [mode][mode] to integrate [`xplr`][xplr] with [`fzf`][fzf]. We'll call it `fzxplr` mode.

First, find the `modes:` field in your config file and add a new mode called `fzxplr`.

```yaml
modes:
  default:
    ...
  fzxplr:
```

Let's map the key `f` to an action that will call [`fzf`][fzf] to search and focus on a file or enter into a directory.

```yaml
modes:
  default:
    ...
  fzxplr:
    name: fzxplr
    extra_help: null
    key_bindings:
      on_key:
        f:
          help: search
          messages:
            - Call:
                command: bash
                args:
                  - -c
                  - |
                      PTH=$(echo -e "${XPLR_DIRECTORY_NODES:?}" | fzf)
                      if [ -d "$PTH" ]; then
                          echo "ChangeDirectory: ${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                      elif [ -f "$PTH" ]; then
                          echo "FocusPath: ${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                      fi
            - SwitchMode: default
      default:
        messages:
          - SwitchMode: default

```
As you can see, the key `f` in mode `fzxplr` (the name can be anything) calls `bash` with arguments `-c` and a script.
`Call`, `SwitchMode`, `ChangeDirectory` and `FocusPath` are [messages][messages], `$XPLR_DIRECTORY_NODES` and `$XPLR_PIPE_MSG_IN` are  [environment variables][environment variables] exported by [`xplr`][xplr] before running the command.

Now that we have our new mode ready, let's add an entry point to this mode via the `default` mode.

```yaml
modes:
  fzxplr:
    ...
  default:
    name: default
    key_bindings:
      on_key:
        f:
          help: fzf mode
          messages:
            - SwitchMode: fzxplr
```

Now let's try out the new [`xplr`][xplr]-[`fzf`][fzf] integration.

![fzxplr](https://s4.gifyu.com/images/xplr9d8b7b05c6bc39ae.gif)

[action]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#action
[mode]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#mode
[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[getting started]:https://github.com/sayanarijit/xplr/wiki/Quickstart#basic-setup
[nnn]:https://github.com/jarun/nnn