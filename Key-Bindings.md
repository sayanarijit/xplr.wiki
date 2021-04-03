The default key bindings are inspired by [`vim`](https://www.vim.org/) and are supposed to be customized via the configuration file.

Like `vim`, `xplr` is a modal file explorer. When the app loads, it's in `default` mode. There are other modes like `create`, `delete`, `number` etc. with different key bindings. You can create your own modes or edit or delete the existing modes to configure `xplr` with your preferred set of key bindings.
 
Press `?` when `xplr` loads to see the global key bindings.

Example (in no order):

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


### go to

 key             | action
 --------------- | ------
 ctrl-c          | cancel & quit
 g               | top
 x               | open in gui


### create file

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 enter           | create file
 esc             | cancel


### action

 key             | action
 --------------- | ------
 !               | shell
 c               | create
 ctrl-c          | cancel & quit [q]
 l               | logs
 s               | selection operations


### create directory

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 enter           | create directory
 esc             | cancel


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


### selection ops

 key             | action
 --------------- | ------
 c               | copy here
 ctrl-c          | cancel & quit
 m               | move here


### number

 key             | action
 --------------- | ------
 backspace       | clear
 ctrl-c          | cancel & quit
 down            | to down [j]
 enter           | to index
 up              | to up [k]
 [0-9]           | input


### delete

 key             | action
 --------------- | ------
 D               | force delete
 ctrl-c          | cancel & quit
 d               | delete