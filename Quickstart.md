Basic setup
-----------

1. Install
   - Arch users can **[install from AUR](https://github.com/sayanarijit/xplr/discussions/8#discussion-3306854)**.

   - ~Nix(OS) users can `nix-env -i -f https://github.com/sayanarijit/xplr/tarball/main`~ (TODO fix).

   - Linux and Mac users can download the standalone binary from the **[latest release](https://github.com/sayanarijit/xplr/releases)**.

   - NetBSD users can install using **[pkgsrc](https://mail-index.netbsd.org/pkgsrc-changes/2021/04/06/msg231942.html)**.

   - Rustaceans can `cargo install xplr`.

2. Create the customizable config file (requires [`yq`](https://github.com/mikefarah/yq))

   Or [copy from here](https://github.com/sayanarijit/.files/blob/Linux/nixpkgs/files/xplr/config.yml).

```bash
mkdir -p ~/.config/xplr

xplr | yq ".config" -y | tee ~/.config/xplr/config.yml

# When the app loads, press `#`
```

3. Check the key bindings in the config file.

4. Run `xplr`.

> **Note:** You don't generally need to create the config file. You can use the default configuration for basic operations. However, creating the config file is recommended because the project is in it's early stage and the defaults might change. Creating the config file will save you from unexpected behaviours when you [upgrade](https://github.com/sayanarijit/xplr/wiki/Upgrade-Guide). Also, the default configuration is very minimal (just enough to get you started) and you'll probably want to adjust it to suit your workflow.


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

#### Next: [explore the features](https://github.com/sayanarijit/xplr/wiki/Features)