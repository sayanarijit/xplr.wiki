## Hackability

[`xplr`][xplr] is built with configurability in mind.
So it allows you to do a vast set of operations and make it behave just the way you want.

You can easily dump the default configuration into an [YAML][yaml] file.

```bash
mkdir -p ~/.config/xplr

xplr | yq ".config" -y | tee ~/.config/xplr/config.yml

# When the app loads, press `#`
```

Then you can tweak the configuration file. And next time when you run `xplr`, it will load
that configuration.

Here are few things you can do with `xplr` configuration:

### - [Hack the UI](https://github.com/sayanarijit/xplr/wiki/UI)
### - [Hack the key bindings](https://github.com/sayanarijit/xplr/wiki/Key-Bindings)
### - [Hack the pipes](https://github.com/sayanarijit/xplr/wiki/Pipes)


## Speed

Although speed is not the primary concern, [`xplr`][xplr] is already fast enough so that you can take it out for a walk into
your `/nix/store` any time you want. I currently [measure the most commonly used operations](https://github.com/sayanarijit/xplr/tree/main/benches) and I have seen it improve significantly over time, and it's only the start.

## Integration

Being super configurable, [`xplr`][xplr] by design integrates well with other tools. [Try this fzf integration tutorial](https://github.com/sayanarijit/xplr/wiki/Key-Bindings#tutorial-adding-a-new-mode) or [this vim plugin](https://github.com/sayanarijit/xplr.vim) if you are not convinced yet.

#### Next: [Explore the plugins][plugins]

[fzf]:https://github.com/junegunn/fzf
[xplr]:https://github.com/sayanarijit/xplr
[vim]:https://www.vim.org/
[messages]:https://github.com/sayanarijit/xplr/wiki/Messages
[environment variables]:https://github.com/sayanarijit/xplr/wiki/Environment-Variables
[key bindings]:https://github.com/sayanarijit/xplr/wiki/Key-Bindings
[yaml]:https://en.wikipedia.org/wiki/YAML
[plugins]:https://github.com/sayanarijit/xplr/wiki/Plugins