[`xplr`][xplr] is already [extensible enough][hacks] even without plugin support. But it would be great if there is a way to share [xplr hacks][hacks] with each other without a lot of copy-pasting.

But as of now, I'm still figuring out how to implement plugin support.

I like [nnn's approach][nnn plugins] of using [pipes][pipes],
but I think we can do better than cloning a repo of difficult-to-port scripts (don't "How?" me yet).

Some plugin ideas to explore:

- port all [nnn plugins][nnn plugins]
- batch rename ([hint](https://linux.die.net/man/1/vidir))
- [fzf][fzf] integration (a better one than the [tutorial][fzf integration tutorial])
- [skim](https://github.com/lotabout/skim) integration
- preview window
- tabs / synced sessions
- disk analyzer mode ([hint](https://github.com/Byron/dua-cli))
- progress bars ([hint](https://github.com/Byron/prodash))
- git integration
- themes
- nice input prompts ([hint](https://github.com/mitsuhiko/dialoguer))
- background jobs ([hint](https://github.com/nukesor/pueue))
- dashboards ([hint](https://github.com/wtfutil/wtf))
- [fselect](https://github.com/jhspetersson/fselect) integration

Do you have any other ideas? I'd like to [hear about it][discussion].

#### Next: [Explore TODO items][todo]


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