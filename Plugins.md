[`xplr`][xplr] is already [extensible enough][hacks] even without plugin support. But it would be great if there is a way to share [xplr hacks][hacks] with each other without a lot of copy-pasting.

But as of now, I'm still figuring out how to implement plugin support.

I like [nnn's approach][nnn plugins] of using [pipes][pipes],
but I think we can do better than cloning a repo of difficult-to-port scripts ([I think I have a guess how](https://github.com/sayanarijit/xplr/discussions/144)).

Some plugin ideas to explore:

- Cross platform, painless support for the [hacks][hacks]
- wasm support
- port all [nnn plugins][nnn plugins]
- port all [clifm plugins](https://github.com/leo-arch/clifm/tree/master/plugins)
- Undo - Redo actions
- preview window
- [duplicate files](https://github.com/pauldreik/rdfind)
- tabs / synced sessions
- [better renaming](http://plasmasturm.org/code/rename/)
- disk analyzer mode ([hint](https://github.com/Byron/dua-cli))
- progress bars ([hint](https://github.com/Byron/prodash))
- git integration
- themes
- nice input prompts ([hint](https://github.com/mitsuhiko/dialoguer))
- background jobs ([hint](https://github.com/nukesor/pueue))
- dashboards ([hint](https://github.com/wtfutil/wtf))
- [fselect](https://github.com/jhspetersson/fselect) integration
- https://github.com/nakabonne/pbgopy
- https://github.com/pkolaczk/fclones
- https://github.com/nivekuil/rip
- https://github.com/dmerejkowsky/ruplacer
- https://github.com/mptre/yank

Do you have any other ideas? I'd like to [hear about it][discussion].

#### Next: [Explore TODO items][todo]


[hacks]:https://github.com/sayanarijit/xplr/wiki/Hacks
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