**This section is slowly moving to https://arijitbasu.in/xplr/en/awesome-plugins.html#integration**

Here's a list of hacks that you can just copy-paste in your config file. Though, some of them might require specific binaries to be installed.

If you have some hacks to add, [please share them here](https://github.com/sayanarijit/xplr/discussions/64).

To start creating your own Hacks, visit the [fzf integration tutorial][fzf integration tutorial].

> **NOTE:** Anywhere I mention [fzf][fzf], you can replace it with the finder of your choice (e.g. [skim](https://github.com/lotabout/skim), [fzy](https://github.com/jhawthorn/fzy)).

> **IMPORTANT:** With `v0.10.*` release, `config.yml` has been deprecated in favor of `init.lua`. Hence, although, the underlying data structure is mostly the same, the syntax needs to be converted to Lua. I have created **[xplr-yml2lua](https://github.com/sayanarijit/xplr-yml2lua)** to help with the migration. It can (partially) convert YAML string into flat/nested Lua tables.

### Fuzzy search with preview

Overwrite the default search functionality with fuzzy search.

<details>
<summary>Expand for details</summary>

[![xplr-fzf.gif](https://s4.gifyu.com/images/xplr-fzf.gif)](https://gifyu.com/image/rG21)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf], [pistol](https://github.com/doronbehar/pistol)
- Tested on: Linux

```lua
xplr.config.modes.builtin.default.key_bindings.on_key["ctrl-f"] = {
  help = "search with preview",
  messages = {
    {
      BashExec = [===[
      PTH=$(cat "${XPLR_PIPE_DIRECTORY_NODES_OUT:?}" | awk -F / '{print $NF}' | fzf --preview "pistol '{}'")
      if [ -d "$PTH" ]; then
        echo ChangeDirectory: "'"$PWD/${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
      else
        echo FocusPath: "'"$PWD/${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
      fi
      ]===]
    },
  },
}
```
</details>

### Trash (trash-cli)

Delete and restore files with [trash-cli](https://github.com/andreafrancia/trash-cli). There are also notifications with [terminal-notifier](https://github.com/julienXX/terminal-notifier) in both steps.

<details>
<summary>Expand for details</summary>

- Author: [@lmburns](https://github.com/lmburns)
- Requires: [trash-cli](https://github.com/andreafrancia/trash-cli), [terminal-notifier](https://github.com/julienXX/terminal-notifier), [fzf]
- Tested on: MacOS

```lua
delkey = xplr.config.modes.builtin.delete.key_bindings.on_key

-- Trash: delete
delkey.d = {
  help = "delete",
  messages = {
      {
        BashExecSilently = [===[
        while IFS= read -r line; do trash-put -- "${line:?}";
        done < "${XPLR_PIPE_RESULT_OUT:?}"
        echo ExplorePwdAsync >> "${XPLR_PIPE_MSG_IN:?}"
        terminal-notifier -title "🗑️  File(s) deleted" -message "File(s) moved to trash"
        ]===],
      },
      "PopMode",
  },
}

-- Trash: restore
delkey.r = {
  help = "restore delete",
  messages = {
    {
      BashExec = [===[
      ftr; echo ExplorePwdAsync >> "${XPLR_PIPE_MSG_IN:?}"
      ]===],
    },
    "PopMode",
  },
}
```

```bash
#!/usr/bin/env zsh

# ftr

zparseopts -D -E -a opt 'l' '-local'

if [[ "${(M)opt[@]:#-(l|-local)}" == -(l|-local) ]]; then
  file="$(trash-list \
    | rg --color=never "$(pwd)" \
    | fzf --delimiter / --with-nth 1,-1 \
    | awk '{print $3}' \
  )"
else
  file="$(trash-list \
    | fzf --delimiter / --with-nth 1,-1 \
    | awk '{print $3}' \
  )"
fi

[ -n "$file" ] && yes 0 | trash-restore "$file" || exit 1
terminal-notifier -title "Trash CLI" -message "File restored"
```
</details>


### Spawn multiple sessions in different windows (Alacritty)

Spawn multiple `xplr` sessions in different windows.
Works perfectly with [this hack](#copy--paste-using-system-clipboard).

<details>
<summary>Expand for details</summary>

[![xplr-sessions.gif](https://s3.gifyu.com/images/xplr-sessions.gif)](https://gifyu.com/image/tBdW)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [alacritty](https://github.com/alacritty/alacritty)
- Tested on: Linux

```yaml
xplr.config.modes.builtin.default.key_bindings.on_key["ctrl-n"] = {
  help = "new session",
  messages = {
    { BashExecSilently = [===[
      alacritty --command xplr &
    ]===] },
  },
}
```
</details>

### Spawn multiple sessions in different tabs  (iTerm2)

Creating a new session that starts with iTerm2.
Works perfectly with [this hack](#copy--paste-using-system-clipboard).

<details>
<summary>Expand for details</summary>

- Author: [@lmburns](https://github.com/lmburns)
- Requires: [iTerm2](https://iterm2.com/)
- Tested on: MacOS

```lua
xplr.config.modes.builtin.default.key_bindings.on_key["ctrl-n"] = {
  help = "new session",
  messages = {
    { BashExecSilently = [[
      osascript <<EOF
      tell application "iTerm2"
        tell current window
          create tab with default profile
          tell current session to write text "xplr"
        end tell
      end tell
    ]] },
  },
}
```
</details>

### Copy & paste using system clipboard

Copy the selected or focused file to the system clipboard using `yy` and paste using `p`.
Works perfectly with [this hack](#spawn-multiple-sessions-in-different-windows).

<details>
<summary>Expand for details</summary>

[![copy.gif](https://s3.gifyu.com/images/copy.gif)](https://gifyu.com/image/tBwL)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [xclip](https://github.com/astrand/xclip)
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          y:
            help: copy
            messages:
              - PopMode
              - SwitchModeCustom: copy
          p:
            help: paste
            messages:
              - BashExecSilently: |
                  xclip-pastefile > /dev/null && echo ExplorePwdAsync >> "${XPLR_PIPE_MSG_IN:?}"

  custom:
    copy:
      name: copy
      key_bindings:
        on_key:
          y:
            help: copy focused file
            messages:
              - BashExecSilently: |
                  xclip-copyfile $(cat "${XPLR_PIPE_RESULT_OUT:?}")
              - PopMode
          esc:
            help: cancel
            messages:
              - PopMode
```
</details>


### Bookmark

Bookmark files using `m` and fuzzy search bookmarks using backtick.

<details>
<summary>Expand for details</summary>

[![xplr-bookmark.gif](https://s4.gifyu.com/images/xplr-bookmark.gif)](https://gifyu.com/image/rGSR)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf]
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          m:
            help: bookmark
            messages:
              - BashExecSilently: |
                  PTH="${XPLR_FOCUS_PATH:?}"
                  if echo "${PTH:?}" >> "${XPLR_SESSION_PATH:?}/bookmarks"; then
                    echo "LogSuccess: ${PTH:?} added to bookmarks" >> "${XPLR_PIPE_MSG_IN:?}"
                  else
                    echo "LogError: Failed to bookmark ${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
          '`':
            help: go to bookmark
            messages:
              - BashExec: |
                  PTH=$(cat "${XPLR_SESSION_PATH:?}/bookmarks" | fzf --no-sort)
                  if [ "$PTH" ]; then
                    echo FocusPath: "'"${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
```
</details>

### Persistent, multi-session bookmark

A bookmark mode that allows for a bookmark file to be used throughout multiple sessions. It is set to the environment variable `$XPLR_BOOKMARK_FILE`. A bookmark can be added, deleted, or jumped to.

<details>
<summary>Expand for details</summary>

- Author: [@lmburns](https://github.com/lmburns)
- Requires: [fzf][fzf], [sd](https://github.com/chmln/sd)
- Tested on: MacOS

```lua
-- Bookmark: mode binding
xplr.config.modes.custom.bookmark = {
  name = "bookmark",
  key_bindings = {
    on_key = {
      m = {
        help = "bookmark dir",
        messages = {
          { BashExecSilently = [[
          PTH="${XPLR_FOCUS_PATH:?}"
          if [ -d "${PTH}" ]; then
            PTH="${PTH}"
          elif [ -f "${PTH}" ]; then
            PTH="$(dirname "${PTH}")"
          fi
          if echo "${PTH:?}" >> "${XPLR_BOOKMARK_FILE:?}"; then
            echo "LogSuccess: ${PTH:?} added to bookmarks" >> "${XPLR_PIPE_MSG_IN:?}"
          else
            echo "LogError: Failed to bookmark ${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
          fi
        ]] },
        },
      },
      g = {
        help = "go to bookmark",
        messages = {
          {
            BashExec = [===[
            PTH=$(cat "${XPLR_BOOKMARK_FILE:?}" | fzf --no-sort)
            if [ "$PTH" ]; then
              echo FocusPath: "'"${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
            fi
            ]===]
          },
        },
      },
      d = {
        help = "delete bookmark",
        messages = {
          { BashExec = [[
          PTH=$(cat "${XPLR_BOOKMARK_FILE:?}" | fzf --no-sort)
          sd "$PTH\n" "" "${XPLR_BOOKMARK_FILE:?}"
        ]] },
        },
      },
      esc = {
        help = "cancel",
        messages = {
          "PopMode",
        },
      },
    },
  },
}
```
</details>

### Another bookmark manager type thing, taken from [wfxr's zsh plugin](https://github.com/wfxr/formarks).

Another bookmark manager type thing, taken from [wfxr's zsh plugin](https://github.com/wfxr/formarks) which has colored output with [fzf][fzf].

<details>
<summary>Expand for details</summary>

- Author: [@lmburns](https://github.com/lmburns)
- Requires: [fzf][fzf], [exa](https://github.com/ogham/exa)
- Tested on: MacOS

```lua
xplr.config.modes.builtin.go_to.key_bindings.on_key.b = {
  help = "bookmark jump",
  messages = {
    { BashExec = [===[
    field='\(\S\+\s*\)'
    esc=$(printf '\033')
    N="${esc}[0m"
    R="${esc}[31m"
    G="${esc}[32m"
    Y="${esc}[33m"
    B="${esc}[34m"
    pattern="s#^${field}${field}${field}${field}#$Y\1$R\2$N\3$B\4$N#"
    PTH=$(sed 's#: # -> #' "$PATHMARKS_FILE"| nl| column -t \
    | gsed "${pattern}" \
    | fzf --ansi \
        --height '40%' \
        --preview="echo {}|sed 's#.*->  ##'| xargs exa --color=always" \
        --preview-window="right:50%" \
    | sed 's#.*->  ##')
    if [ "$PTH" ]; then
      echo ChangeDirectory: "'"${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
    fi
    ]===] }
  }
}
```
</details>

### Fuzzy search history

Fuzzy search the last visited directories.

<details>
<summary>Expand for details</summary>

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf]
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          ctrl-h:
            help: history
            messages:
              - BashExec: |
                  PTH=$(cat "${XPLR_PIPE_HISTORY_OUT:?}" | sort -u | fzf --no-sort)
                  if [ "$PTH" ]; then
                    echo ChangeDirectory: "'"${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
```
</details>


### Batch rename

Batch rename the selected or visible files and directories in $PWD.

<details>
<summary>Expand for details</summary>

[![xplr-rename.gif](https://s4.gifyu.com/images/xplr-rename.gif)](https://gifyu.com/image/rGbo)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [pipe-rename](https://github.com/marcusbuffett/pipe-rename)
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          R:
            help: batch rename
            messages:
              - BashExec: |
                  SELECTION=$(cat "${XPLR_PIPE_SELECTION_OUT:?}")
                  NODES=${SELECTION:-$(cat "${XPLR_PIPE_DIRECTORY_NODES_OUT:?}")}
                  if [ "$NODES" ]; then
                    echo -e "$NODES" | renamer
                    echo ExplorePwdAsync >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
```
</details>


### Send/receive files via QR code on LAN

<details>
<summary>Expand for details</summary>

[![xplr-qr.gif](https://s4.gifyu.com/images/xplr-qr.gif)](https://gifyu.com/image/rGzL)

Share the selected or focused files or receive files in $PWD via QR code on LAN.

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [qrcp](https://github.com/claudiodangelis/qrcp)
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          Q:
            help: send/receive via QR
            messages:
              - SwitchModeCustom: qrcp

  custom:
    qrcp:
      name: qrcp
      key_bindings:
        on_key:
          s:
            help: send
            messages:
              - BashExec: |
                  qrcp send --keep-alive -- $(cat "${XPLR_PIPE_RESULT_OUT:?}")
          r:
            help: receive
            messages:
              - BashExec: |
                  qrcp receive --keep-alive
          esc:
            help: cancel
            messages:
              - PopMode
```
</details>


### Serve $PWD

Serve $PWD using a static web server via LAN.

<details>
<summary>Expand for details</summary>

![xplr-serve765d076f20239d9d.gif](https://user-images.githubusercontent.com/11632726/115191745-7bdf3200-a107-11eb-8a4f-c5aee15e0df6.gif)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [sfz](https://github.com/weihanglo/sfz), [fzf][fzf]
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          S:
            help: serve $PWD
            messages:
              - BashExec: |
                  IP=$(ip addr | grep -w inet | cut -d/ -f1 | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | fzf --prompt 'Select IP > ')
                  echo "IP: ${IP:?}"
                  read -p "Port (default 5000): " PORT
                  echo
                  sfz --all --cors --no-ignore --bind ${IP:?} --port ${PORT:-5000} . &
                  sleep 1 && read -p '[press enter to exit]'
                  kill -9 %1
```
</details>

### Disk usage (ncdu)

Get the disk usage of the files under $PWD.

<details>
<summary>Expand for details</summary>

[![xplr-ncdu.gif](https://s4.gifyu.com/images/xplr-ncdu.gif)](https://gifyu.com/image/rGzo)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [ncdu](https://github.com/rofl0r/ncdu)
- Tested on: Linux

```lua
xplr.config.modes.builtin.default.key_bindings.on_key.D = {
  help = "new session",
  messages = {
    { BashExec = "ncdu" },
    "ClearScreen",
  },
}
```
</details>

### Disk usage (dua-cli)

Get the disk usage of the files under $PWD ([with selection support](https://github.com/Byron/dua-cli/issues/87)).

<details>
<summary>Expand for details</summary>

[![xplr-dua.gif](https://s4.gifyu.com/images/xplr-dua.gif)](https://gifyu.com/image/rGze)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [dua-cli](https://github.com/Byron/dua-cli)
- Tested on: Linux

```lua
xplr.config.modes.builtin.default.key_bindings.on_key.D = {
  help = "disk usage",
  messages = {
    {
      BashExec = [===[
      SELECTED=$(dua i)
      if [ "$SELECTED" ]; then
        while read -r line; do
          echo SelectPath: '"'${PWD:?}/${line:?}'"' >> "${XPLR_PIPE_MSG_IN:?}"
        done <<< "$SELECTED"
      fi
      ]===]
    },
    "ClearScreen",
  },
}
```
</details>

### Disk usage (diskonaut)

Get the disk usage of the files under $PWD.

<details>
<summary>Expand for details</summary>

[![xplr-diskonaut.gif](https://s4.gifyu.com/images/xplr-diskonaut.gif)](https://gifyu.com/image/rGMv)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [diskonaut](https://github.com/imsnif/diskonaut)
- Tested on: Linux

```lua
xplr.config.modes.builtin.default.key_bindings.on_key.D = {
  help = "new session",
  messages = {
    { BashExec = "diskonaut" },
    "ClearScreen",
  },
}
```
</details>


### [paste.rs](https://paste.rs) integration

Paste files to [paste.rs](https://paste.rs), open and delete using fuzzy search.

<details>
<summary>Expand for details</summary>

[![xplr-paste-rs.gif](https://s4.gifyu.com/images/xplr-paste-rs.gif)](https://gifyu.com/image/t3t8)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf], [sd](https://github.com/chmln/sd), [curl](https://github.com/curl/curl)
- Tested on: Linux

```yaml
modes:
  custom:
    paste.rs:
      name: paste.rs
      key_bindings:
        on_key:
          p:
            help: paste
            messages:
              - BashExec: |
                  PTH=$(basename "${XPLR_FOCUS_PATH:?}")
                  DEST="${XPLR_SESSION_PATH:?}/paste.rs.list"
                  curl --data-binary "@${PTH:?}" "https://paste.rs" | tee -a "${DEST:?}"
                  echo
                  read -p "[enter to continue]"
              - PopMode
          l:
            help: list
            messages:
              - BashExec: |
                  cat "${XPLR_SESSION_PATH:?}/paste.rs.list"
                  echo
                  read -p "[enter to continue]"
              - PopMode
          o:
            help: search and open
            messages:
              - BashExec: |
                  DEST="${XPLR_SESSION_PATH:?}/paste.rs.list"
                  URL=$(fzf --preview "curl -s '{}'" < "${DEST:?}")
                  if [ "$URL" ]; then
                    OPENER=$(which xdg-open)
                    ${OPENER:-open} "${URL:?}"
                  fi
              - PopMode
          d:
            help: search and delete
            messages:
              - BashExec: |
                  DEST="${XPLR_SESSION_PATH:?}/paste.rs.list"
                  URL=$(fzf --preview "curl -s '{}'" < "${DEST:?}")
                  if [ "$URL" ]; then
                    curl -X DELETE "${URL:?}"
                    sd "${URL:?}\n" "" "${DEST:?}"
                    echo
                    read -p "[enter to continue]"
                  fi
              - PopMode
          esc:
            help: cancel
            messages:
              - PopMode

  builtin:
    default:
      key_bindings:
        on_key:
          P:
            help: paste.rs
            messages:
              - PopMode
              - SwitchModeCustom: paste.rs
```
</details>

### Organize files (f2)

Organize the files under $PWD.

<details>
<summary>Expand for details</summary>

[![xplr-f2.gif](https://s3.gifyu.com/images/xplr-f2.gif)](https://gifyu.com/image/56oW)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [f2](https://github.com/ayoisaiah/f2)
- Tested on: Linux

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          O:
            help: organize files
            messages:
              - PopMode
              - SwitchModeCustom: f2

  custom:
    f2:
      name: f2
      key_bindings:
        on_key:
          u:
            help: dry run undo
            messages:
              - BashExec: |
                  f2 -u
                  read -p '[press enter to continue]'
              - PopMode
          U:
            help: undo
            messages:
              - BashExecSilently: |
                  f2 -u -x
              - ExplorePwdAsync
          b:
            help: dry run org books
            messages:
              - BashExec: |
                  f2 -F -r '{{xt.Title}} by {{xt.Creator}}{{ext}}'
                  read -p '[press enter to continue]'
          B:
            help: org books
            messages:
              - BashExecSilently: |
                  f2 -F -r '{{xt.Title}} by {{xt.Creator}}{{ext}}' -x
              - ExplorePwdAsync
          m:
            help: dry run org music
            messages:
              - BashExec: |
                  f2 -F -f '(\d+).*' -r '{{id3.artist}}/{{id3.album}}/$1-{{id3.title}}{{ext}}'
                  read -p '[press enter to continue]'
          M:
            help: org music
            messages:
              - BashExecSilently: |
                  f2 -F -f '(\d+).*' -r '{{id3.artist}}/{{id3.album}}/$1-{{id3.title}}{{ext}}' -x
              - ExplorePwdAsync
          i:
            help: dry run org images
            messages:
              - BashExec: |
                  f2 -F -r '{{x.dt.YYYY}}/{{x.dt.MMM}}-{{x.dt.DD}}-{{x.dt.YYYY}}_{{x.dt.H}}-{{x.dt.mm}}-{{x.dt.ss}}_{{x.make}}-{{x.model}}{{ext}}'
                  read -p '[press enter to continue]'
          I:
            help: org images
            messages:
              - BashExecSilently: |
                  f2 -F -r '{{x.dt.YYYY}}/{{x.dt.MMM}}-{{x.dt.DD}}-{{x.dt.YYYY}}_{{x.dt.H}}-{{x.dt.mm}}-{{x.dt.ss}}_{{x.make}}-{{x.model}}{{ext}}' -x
              - ExplorePwdAsync
          esc:
            help: cancel
            messages:
              - PopMode
```
</details>

### Auto jump (zoxide)

Jump to any directory using zoxide. [autojump](https://github.com/wting/autojump) can be used as well, by replacing the `zoxide` command with `PTH=$(autojump -s | tac | awk 'NR>7{print $2}' | fzf)`.

<details>
<summary>Expand for details</summary>

- Author: [@lmburns](https://github.com/lmburns)
- Requires: [zoxide](https://github.com/ajeetdsouza/zoxide)
- Tested on: MacOS

```lua
xplr.config.modes.builtin.default.key_bindings.on_key.Z = {
  help = "zoxide jump",
  messages = {
    { BashExec = [===[
      PTH=$(zoxide query -i)
      if [ "$PTH" ]; then
        echo ChangeDirectory: "'"${PTH:?}"'" >> "${XPLR_PIPE_MSG_IN:?}"
      fi
    ]===] }
  }
}
```
</details>

#### Related: [Explore the UI hacks](https://github.com/sayanarijit/xplr/wiki/Themes)

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)

[skim]:https://github.com/lotabout/skim
[hacks]:https://github.com/sayanarijit/xplr/wiki/Features#hackability
[fzf]:https://github.com/junegunn/fzf
[discussion]:https://github.com/sayanarijit/xplr/discussions/2
[nnn plugins]:https://github.com/jarun/nnn/tree/master/plugins#nnn-plugins
[vim plugin]:https://github.com/sayanarijit/xplr.vim
[fzf integration tutorial]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#tutorial-adding-a-new-mode
[features]:https://github.com/sayanarijit/xplr/wiki/Features
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[todo]:https://github.com/sayanarijit/xplr/wiki/TODO
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings
[pipes]:https://github.com/sayanarijit/xplr/wiki/Pipes
[hacks]:https://github.com/sayanarijit/xplr/wiki/Hacks