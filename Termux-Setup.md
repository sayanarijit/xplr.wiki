Please note that there are a lot of things to improve for fully compatible Termux support. If you really would like to get first-class termux support, [please let me know](https://github.com/sayanarijit/xplr/discussions).

- Install cargo
  ```bash
  pkg install rustc cargo
  ```

- Install `xplr`
  ```bash
  cargo install --force xplr
  ```

- Setup storage
  ```bash
  termux-setup-storage
  ```

- Setup config and runtime dir
  ```bash
  export XDG_CONFIG_HOME="~/storage/home/$USER/.config"
  export XDG_RUNTIME_DIR="~/storage/run/user/$USER"

  mkdir -p "$XDG_CONFIG_HOME" "$XDG_RUNTIME_DIR"
  ```

- Run
  ```bash
  xplr
  ```