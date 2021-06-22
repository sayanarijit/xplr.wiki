Basic setup
-----------

1. Install

   The **latest** standalone binaries for **Linux** and **macOS** can be downloaded from the **[releases](https://github.com/sayanarijit/xplr/releases)** page. Others can install from **[crates.io](https://crates.io/crates/xplr)** (requires [Rust](https://www.rust-lang.org/tools/install), [gcc](https://gcc.gnu.org/), [make](https://www.gnu.org/software/make/)).
     <details>
       <summary>Instructions</summary>
       <pre>cargo install --force xplr</pre>
     </details>

   The following repositories are <b>maintained by the community</b> and may lag behind the latest version.

   - **Arch Linux** users can **[install from the official community repo](https://archlinux.org/packages/community/x86_64/xplr)** or from **[AUR](https://aur.archlinux.org/packages/?O=0&SeB=n&K=xplr&outdated=&SB=n&SO=a&PP=50&do_Search=Go)** (desktop file and example included).
     <details>
       <summary>Using pacman from community repo</summary>
       <pre>sudo pacman -Syu xplr</pre>
     </details>

     <details>
       <summary>Using paru/yay/pamac or other AUR helper</summary>
       <pre><code>
       paru -S xplr-bin  # binary version
       paru -S xplr-git  # git version
       </code></pre>
     </details>

   - **Void Linux** users follow the **[void-templates setup](https://github.com/shubham-cpp/void-pkg-templates)** guide.

   - **Nix(OS)** users can **[install from nixpkgs](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/misc/xplr)**.
     <details>
       <summary>Instructions</summary>
       <pre>nix-env -f https://github.com/NixOS/nixpkgs/tarball/master -iA xplr</pre>
     </details>

   - **macOS** users can install from **[MacPorts](https://ports.macports.org/port/xplr/summary)** or **[Homebrew](https://formulae.brew.sh/formula/xplr)**.
     <details>
       <summary>MacPorts instructions</summary>
       <pre>sudo port selfupdate && sudo port install xplr</pre>
     </details>
     <details>
       <summary>Homebrew instructions</summary>
       <pre>brew install xplr</pre>
       Or from the HEAD branch
       <pre>brew install --head xplr</pre>
     </details>

   - **FreeBSD** users can **[install from ports](https://cgit.freebsd.org/ports/plain/misc/xplr/)**.

   - **NetBSD** users can **[install from pkgsrc](https://pkgsrc.se/sysutils/xplr)**.
     <details>
       <summary>Instructions</summary>
       If you are following the HEAD branch, install using the following command
       <pre>pkgin install xplr</pre>
       Or build from source
       <pre>cd /usr/pkgsrc/sysutils/xplr && make install</pre>

       If you are following the STABLE branch, steps are the same, but you need to wait for the next Q-release.
     </details>

   - **Termux** users follow the **[Termux setup](https://github.com/sayanarijit/xplr/wiki/Termux-Setup)** guide.


2. Create the customizable config file

   ```bash
   mkdir -p ~/.config/xplr

   version="$(xplr | grep ^version: | cut -d' ' -f 2)"

   # When the app loads, press `#`

   echo version = '"'${version:?}'"' > ~/.config/xplr/init.lua
   ```

   Then **[copy from here](https://github.com/sayanarijit/xplr/blob/main/src/init.lua)** and remove / comment out what you don't want to customize.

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

Check out some advanced [tips](https://github.com/sayanarijit/xplr/discussions/254#discussion-3406009) and [aliases](https://github.com/sayanarijit/xplr/discussions/241#discussioncomment-832755).

#### Next: [Explore the features](https://github.com/sayanarijit/xplr/wiki/Features)