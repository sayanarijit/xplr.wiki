Pipes provide a way to interact with the [`xplr`][xplr] sessions from different programs. This, along with the [environment variables][environment variables] allows [`xplr`][xplr] to integrate with the other tools.

Each [`xplr`][xplr] session will create its own set of input and output pipes.

As of now, these are the available pipes

Pipe | Purpose
---- | -------
`msg_in` | read [messages][messages] from other programs
`focus_out` | writes the focused node path for other programs to read
`selection_out` | writes the new-line delimited selected paths for other programs to read
`mode_out` | writes the current mode name for other programs to read

We can pass messages to a running [`xplr`][xplr] session if we know its runtime path, which is made unique by the session's `$XPLR_PID`. Generally the input pipe is a file named `msg_in` inside `$XPLR_SESSION_PATH/pipe/`, also exported as `$XPLR_PIPE_MSG_IN`.

Example message passing:

```bash
echo ChangeDirectory: /tmp >> "${XPLR_PIPE_MSG_IN:?}"
echo FocusNext >> "${XPLR_PIPE_MSG_IN:?}"
```

[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables