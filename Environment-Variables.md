Before calling a command, [`xplr`][xplr] sets a few environment variables. You can see them by invoking a shell in a directory.

With the [default key bindings][default key bindings], run `xplr` and then press `:!`. This will drop you into `bash`.

Then you can run

```bash
env | grep ^XPLR_
```

Example output:

```bash
XPLR_FOCUS_INDEX=0
XPLR_PIPE_SELECTION_OUT=/run/user/1000/xplr/session/234404/pipe/selection_out
XPLR_INPUT_BUFFER=
XPLR_SELECTION=
XPLR_RESULT=/home/sayanarijit/Documents/GitHub/xplr/benches
XPLR_PID=234404
XPLR_PIPE_MSG_IN=/run/user/1000/xplr/session/234404/pipe/msg_in
XPLR_APP_YAML=---
XPLR_FOCUS_PATH=/home/sayanarijit/Documents/GitHub/xplr/benches
XPLR_SESSION_PATH=/run/user/1000/xplr/session/234404
XPLR_DIRECTORY_NODES=/home/sayanarijit/Documents/GitHub/xplr/benches
XPLR_LOGS=
XPLR_PIPE_FOCUS_OUT=/run/user/1000/xplr/session/234404/pipe/focus_out
XPLR_GLOBAL_HELP_MENU=### create file
```

This is a list of the variables exported by [`xplr`][xplr]. Many variables (e.g. `$XPLR_RESULT`, `$XPLR_SELECTION` etc.) will
contain multi-line values. So you need to use the `echo -e "$var"` syntax while printing them and `read -r var` while reading from them.

[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings
[default key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings#the-default