Before calling a command, [`xplr`][xplr] sets a few environment variables. You can see them by invoking a shell in a directory.

With the [default key bindings][default key bindings], run `xplr` and then press `:!`. This will drop you into `bash`.

Then you can run

```bash
env | grep ^XPLR_
```

Example output:

```bash
XPLR_FOCUS_INDEX=0
XPLR_MODE=action to
XPLR_CONFIG_VERSION=v0.7.0
XPLR_PIPE_SELECTION_OUT=/run/user/1000/xplr/session/24159/pipe/selection_out
XPLR_INPUT_BUFFER=
XPLR_PIPE_GLOBAL_HELP_MENU_OUT=/run/user/1000/xplr/session/24159/pipe/global_help_menu_out
XPLR_PID=24159
XPLR_PIPE_MSG_IN=/run/user/1000/xplr/session/24159/pipe/msg_in
XPLR_PIPE_LOGS_OUT=/run/user/1000/xplr/session/24159/pipe/logs_out
XPLR_PIPE_RESULT_OUT=/run/user/1000/xplr/session/24159/pipe/result_out
XPLR_PIPE_HISTORY_OUT=/run/user/1000/xplr/session/24159/pipe/history_out
XPLR_FOCUS_PATH=/home/sayanarijit/Applications
XPLR_SESSION_PATH=/run/user/1000/xplr/session/24159
XPLR_PIPE_FOCUS_OUT=/run/user/1000/xplr/session/24159/pipe/focus_out
XPLR_APP_VERSION=v0.7.2
XPLR_PIPE_DIRECTORY_NODES_OUT=/run/user/1000/xplr/session/24159/pipe/directory_nodes_out
```


[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings
[default key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#the-default