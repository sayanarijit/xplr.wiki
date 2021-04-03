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

Here are the things you can do with `xplr` configuration:

### Custom UI

The default [configuration](https://github.com/sayanarijit/xplr/blob/main/src/config.rs) comes with a minimal UI setup.

* You can set the colors by tweaking the `fg` and `bg` fields.
  Example values are: `Red`, `Green`, `Blue`, `Rgb: [100, 100, 100]`, `Indexed: 10` etc.
  [See this](https://docs.rs/tui/0.14.0/tui/style/enum.Color.html).

* You can tweak the text style for e.g. **bold**, *italic* ***bold and italic***  using different combinations of the `add_modifier` and `sub_modifier` fields.
  Example values:

  **bold**:

  ```yaml
  add_modifier:
    bits: 1
  sub_modifier:
    bits: 0
  ```

  <u>underlined</u>:

  ```yaml
  add_modifier:
    bits: 10
  sub_modifier:
    bits: 0
  ```

  *italic with inverted colors*

  ```yaml
  add_modifier:
    bits: 100
  sub_modifier:
    bits: 0
  ```

* You can set the icons and style of each table row based on the file type (`directoty`, `file`, `symlink`), mime essence (e.g. `text/plain`), extension `.md`, or the special file names e.g. `Makefile`, `Pipfile`.

  Example:

  ```yaml
  filetypes:
    directory:
      icon: 
      style:
        fg: Cyan
        bg: null
        add_modifier:
          bits: 0
        sub_modifier:
          bits: 0
    file:
      icon: 
    symlink:
      icon: 
    mime_essence:
      text/plain:
        icon: 
      text/csv:
        icon: 
    extension:
      rs:
        icon: 
        style:
          fg: Red
          bg: null
          add_modifier:
            bits: 0
          sub_modifier:
            bits: 0
    special:
      Cargo.toml:
        icon: 
  ```
  And you get something that looks like
  ![pic](https://s4.gifyu.com/images/imagef57f9b1c496600a1.png)