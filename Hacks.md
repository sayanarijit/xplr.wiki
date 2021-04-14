Here is a list of hacks that you can just copy-paste in your config file. Though, some of them might require specific binaries to be installed.

If you have some hacks to add, [please share here](https://github.com/sayanarijit/xplr/discussions/64).

### fzf search

Requires: [fzf](https://github.com/junegunn/fzf)

```yaml
modes:
  builtin:
    default:
      key_bindings:
        on_key:
          ctrl-f:
            help: search
            messages:
              - BashExec: |
                  PTH=$(cat "${XPLR_PIPE_DIRECTORY_NODES_OUT:?}" | awk -F / '{print $NF}' | fzf)
                  if [ -d "$PTH" ]; then
                      echo "ChangeDirectory: $PWD/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  elif [ -f "$PTH" ]; then
                      echo "FocusPath: $PWD/${PTH:?}" >> "${XPLR_PIPE_MSG_IN:?}"
                  fi
              - SwitchMode: default
```

### 