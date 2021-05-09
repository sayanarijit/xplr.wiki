Basic setup
-----------

1. Install
   - Arch users can **[install from the official community repo](https://archlinux.org/packages/community/x86_64/xplr)** (desktop file included).
     <details>
       <summary>Instructions</summary>
       <pre>pacman -S xplr</pre>
     </details>

   - Nix(OS) users can `nix-env -f https://github.com/NixOS/nixpkgs/tarball/master -iA xplr`.

   - macOS users can install from **[macports](https://github.com/sayanarijit/xplr/discussions/24)** or **[homebrew](https://github.com/sayanarijit/xplr/discussions/72#discussion-3324563)**.

   - FreeBSD users can ***[install from ports](https://cgit.freebsd.org/ports/plain/misc/xplr/)**.

   - NetBSD users can **[install from pkgsrc](https://pkgsrc.se/sysutils/xplr)**.
     <details>
       <summary>Instructions</summary>
       If you are following the HEAD branch, install using the following command
       <pre>pkgin install xplr</pre>
       Or build from source
       <pre>cd /usr/pkgsrc/sysutils/xplr && make install</pre>

       If you are following the STABLE branch, steps are the same, but you need to wait for the next Q-release.
     </details>

   - Rustaceans can `cargo install --force xplr`.

   - **[Standalone binaries](https://github.com/sayanarijit/xplr/releases)** for Linux and macOS are also available.

   - Termux users follow the **[Termux setup](https://github.com/sayanarijit/xplr/wiki/Termux-Setup)**.


2. Create the customizable config file

   ```bash
   mkdir -p ~/.config/xplr

   xplr | grep ^version: | tee ~/.config/xplr/config.yml

   # When the app loads, press `#`
   ```

   Or **[copy from here](https://github.com/sayanarijit/xplr/blob/main/src/config.yml)** (remove what you don't want to customize).

3. Run `xplr`.

> **Note:** You don't generally need to create the config file. You can use the default configuration for basic operations. However, creating the config file is recommended because the project is in its early stage and the defaults might change. Creating the config file will save you from unexpected behavior when you [upgrade](https://github.com/sayanarijit/xplr/wiki/Upgrade-Guide). Also, the default configuration is very minimal (just enough to get you started) and you'll probably want to adjust it to suit your workflow.


Some example usage
------------------

```bash
# xplr works best with aliases
alias x="xplr"

# Change directory
alias xcd='cd "$(xplr)"'

# Edit file(s)
vim $(xplr)

# Copy file(s)
cp -var $(xplr) "$(xplr)"

# Search and move file(s)
mv -v $(fzf) "$(xplr)"
```

#### Next: [Explore the features](https://github.com/sayanarijit/xplr/wiki/Features)