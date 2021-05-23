Exec executing a command, pipes provide a way to interact with the [`xplr`][xplr] sessions from different programs. This, along with the [environment variables][environment variables] allows [`xplr`][xplr] to integrate with the other tools.

Each [`xplr`][xplr] session will create its own set of input and output pipes.

As of now, these are the available pipes

Pipe | Purpose
---- | -------
`$XPLR_PIPE_MSG_IN` | read [messages][messages] from other programs.
`$XPLR_PIPE_FOCUS_OUT` | write the focused node path for other programs to read.
`$XPLR_PIPE_SELECTION_OUT` | write the new-line delimited selected paths for other programs to read.
`$XPLR_PIPE_GLOBAL_HELP_MENU_OUT` | write the global help menu for anyone to read.
`$XPLR_PIPE_LOGS_OUT` | write the logs for anyone to read.
`$XPLR_PIPE_RESULT_OUT` | write the currect result (selection or focused path).
`$XPLR_PIPE_DIRECTORY_NODES_OUT` | write the absolute path of filtered nodes in present working directory.
`$XPLR_PIPE_HISTORY_OUT` | the dynamic history of last visited directories.

We can pass messages to a running [`xplr`][xplr] session if we know its runtime path, which is made unique by the session's `$XPLR_PID`. Generally the input pipe is a file named `msg_in` inside `$XPLR_SESSION_PATH/pipe/`, also exported as `$XPLR_PIPE_MSG_IN`.

Example message passing:

```bash
echo ChangeDirectory: /tmp >> "${XPLR_PIPE_MSG_IN:?}"
echo FocusNext >> "${XPLR_PIPE_MSG_IN:?}"
```

> **Note:** Pipes are not available when calling Lua functions, because Lua can directly read the whole app state from the given argument and return the output messages, enabling better interaction than what the pipes allow.

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)

[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables