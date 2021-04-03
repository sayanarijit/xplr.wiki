## Hackability

[`xplr`](https://github.com/sayanarijit/xplr) is built with hackability in mind.
So it allows you to do a vast set of operations and make it behave just the way you want.

You can easily dump the default configuration in a [YAML](https://en.wikipedia.org/wiki/YAML) file.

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