Basic setup
-----------

1. Install

```bash
cargo install xplr
```

2. Create the customizable config file (requires [`yq`](https://github.com/mikefarah/yq))

```bash
mkdir -p ~/.config/xplr

xplr | yq ".config" -y | tee ~/.config/xplr/config.yml

# When the app loads, press `#`
```

3. Check the key bindings in the config file.

4. Run `xplr`.


Some example usage
------------------

```bash
# Change directory
alias x='cd "$(xplr)"'

# Edit file
vim "$(xplr)"

# Copy file(s)
cp "$(xplr)" "$(xplr)/"

# Search and move file
mv "$(fzf)" "$(xplr)/"
```

#### Next, [explore the features](https://github.com/sayanarijit/xplr/wiki/Features).