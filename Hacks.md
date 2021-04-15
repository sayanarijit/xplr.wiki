Here's a list of hacks that you can just copy-paste in your config file. Though, some of them might require specific binaries to be installed.

If you have some hacks to add, [please them share here](https://github.com/sayanarijit/xplr/discussions/64).

To start creating your own hacks, visit the [fzf integration tutotial][fzf integration tutorial].

### Fuzzy search with preview

Overwrite the default search functionality with fuzzy search.

[![xplr-fzf.gif](https://s4.gifyu.com/images/xplr-fzf.gif)](https://gifyu.com/image/rG21)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf], [pistol](https://github.com/doronbehar/pistol)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          ctrl-f:
            help: search with preview
            messages:
              - BashExec: |
                  PTH=$(cat "${XPLR_PIPE_DIRECTORY_NODES_OUT:?}" | awk -F / '{print $NF}' | fzf --preview "pistol {}")
                  if [ -d "$PTH" ]; then
                      echo "ChangeDirectory: $PWD/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  elif [ -f "$PTH" ]; then
                      echo "FocusPath: $PWD/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
              - SwitchMode: default
```
</details>

### Copy & paste using system clipboard

Copy the file content to the system clipboard using `yy` and paste using `p`.

[![xplr-clip.gif](https://s4.gifyu.com/images/xplr-clip.gif)](https://gifyu.com/image/rGSm)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [xclip](https://github.com/astrand/xclip)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          y:
            help: copy
            messages:
              - SwitchMode: copy
          p:
            help: paste
            messages:
              - BashExecSilently: |
                  FNAME=$(cat "${XPLR_SESSION_PATH:?}/clipboardfilename")
                  echo "SwitchMode: paste" >> "${XPLR_PIPE_MSG_IN:?}"
                  echo "BufferInput: $FNAME" >> "${XPLR_PIPE_MSG_IN:?}"
  custom:
    copy:
      key_bindings:
        on_key:
          y:
            help: copy focused file
            messages:
              - BashExecSilently: |
                  PTH="${XPLR_FOCUS_PATH:?}"
                  if [ -f "${PTH:?}" ] && xclip -sel clip < "${PTH:?}"; then
                    echo "$(basename ${PTH:?}")" > "${XPLR_SESSION_PATH:?}/clipboardfilename"
                    echo "LogSuccess: copied to clipboard" >> "${XPLR_PIPE_MSG_IN:?}"
                  else
                    echo "LogError: failed to copy" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
              - SwitchMode: default
          esc:
            help: cancel
            messages:
              - SwitchMode: default
    paste:
      key_bindings:
        on_key:
          esc:
            help: cancel
            messages:
              - SwitchMode: default
          backspace:
            help: clear
            messages:
              - BufferInput: ""
          enter:
            help: paste
            messages:
              - BashExecSilently: |
                  if xclip -o -sel clip > "${XPLR_INPUT_BUFFER:?}"; then
                    echo "LogSuccess: paste successful" >> "${XPLR_PIPE_MSG_IN:?}"
                    echo Explore >> "${XPLR_PIPE_MSG_IN:?}"
                  else
                    echo "LogError: failed to paste" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
              - SwitchMode: default
        default:
          messages:
            - BufferInputFromKey
```
</details>


### Bookmark

Bookmark files using `m` and fuzzy search bookmarks using backtick.

[![xplr-bookmark.gif](https://s4.gifyu.com/images/xplr-bookmark.gif)](https://gifyu.com/image/rGSR)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [fzf][fzf]
- Tested on: Linux

<details>
<summary>Expand for code</summary>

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
                  PTH=$(cat "${XPLR_SESSION_PATH:?}/bookmarks" | fzf)
                  echo "FocusPath: ${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
```
</details>

### Batch rename

Batch rename the selected or visible files and directories in $PWD.

[![xplr-rename.gif](https://s4.gifyu.com/images/xplr-rename.gif)](https://gifyu.com/image/rGbo)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [mmv](https://github.com/itchyny/mmv)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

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
                  mmv $NODES
                  echo Explore >> "${XPLR_PIPE_MSG_IN:?}"
```
</details>


### Share files via QR code on LAN

[![xplr-qr.gif](https://s4.gifyu.com/images/xplr-qr.gif)](https://gifyu.com/image/rGzL)

Share the selected or focused files via QR code on LAN.

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [qrcp](https://github.com/claudiodangelis/qrcp)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          Q:
            help: share via QR
            messages:
              - BashExec: |
                  qrcp --keep-alive $(cat "${XPLR_PIPE_RESULT_OUT:?}") &
                  read -p "[Enter when done]"
                  kill %1
```
</details>


### Serve $PWD

Serve $PWD using a static web server via LAN.

[![xplr-serve.gif](https://s4.gifyu.com/images/xplr-serve.gif)](https://gifyu.com/image/rGzc)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [sfz](https://github.com/weihanglo/sfz)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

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
                  ip addr
                  sfz --all --cors --no-ignore --bind 0.0.0.0 . &
                  read -p "[Enter when done]"
                  kill %1
```
</details>

### Disk usage (ncdu)

Get the disk usage of the files under $PWD.

[![xplr-ncdu.gif](https://s4.gifyu.com/images/xplr-ncdu.gif)](https://gifyu.com/image/rGzo)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [ncdu](https://github.com/rofl0r/ncdu)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          D:
            help: disk usage
            messages:
              - BashExec:
                  ncdu
              - ClearScreen
```
</details>

### Disk usage (dua-cli)

Get the disk usage of the files under $PWD.

[![xplr-dua.gif](https://s4.gifyu.com/images/xplr-dua.gif)](https://gifyu.com/image/rGze)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [dua-cli](https://github.com/Byron/dua-cli)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          D:
            help: disk usage
            messages:
              - BashExec:
                  dua i
              - ClearScreen
```
</details>

### Disk usage (diskonaut)

Get the disk usage of the files under $PWD.

[![xplr-diskonaut.gif](https://s4.gifyu.com/images/xplr-diskonaut.gif)](https://gifyu.com/image/rGMv)

- Author: [@sayanarijit](https://github.com/sayanarijit)
- Requires: [diskonaut](https://github.com/imsnif/diskonaut)
- Tested on: Linux

<details>
<summary>Expand for code</summary>

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          D:
            help: disk usage
            messages:
              - BashExec:
                  diskonaut
              - ClearScreen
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