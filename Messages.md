You can think of [`xplr`][xplr] as a server. Like web servers wait for HTTP requests, [`xplr`][xplr] waits for [messages][messages].

[`xplr`][xplr] generally reads messages from multiple sources like [keyboard input][key bindings], [pipes][pipes] etc. Hence, you can control each [`xplr`][xplr] session many ways.

As of writing, [`xplr`][xplr] supports the following messages:

```
    Explore,
    Refresh,
    ClearScreen,
    FocusNext,
    FocusNextByRelativeIndex(usize),
    FocusNextByRelativeIndexFromInput,
    FocusPrevious,
    FocusPreviousByRelativeIndex(usize),
    FocusPreviousByRelativeIndexFromInput,
    FocusFirst,
    FocusLast,
    FocusPath(String),
    FocusPathFromInput,
    FocusByIndex(usize),
    FocusByIndexFromInput,
    FocusByFileName(String),
    ChangeDirectory(String),
    Enter,
    Back,
    BufferInput(String),
    BufferInputFromKey,
    SetInputBuffer(String),
    ResetInputBuffer,
    SwitchMode(String),
    Call(Command),
    Select,
    UnSelect,
    ToggleSelection,
    ClearSelection,
    AddNodeFilter(NodeFilterApplicable),
    RemoveNodeFilter(NodeFilterApplicable),
    ToggleNodeFilter(NodeFilterApplicable),
    AddNodeFilterFromInput(NodeFilterFromInput),
    ResetNodeFilters,
    LogInfo(String),
    LogSuccess(String),
    LogError(String),
    PrintResultAndQuit,
    PrintAppStateAndQuit,
    Debug(String),
    Terminate,
```

[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[pipes]:https://github.com/sayanarijit/xplr/wiki/Pipes
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings