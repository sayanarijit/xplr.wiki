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
  export XDG_RUNTIME_DIR="~/run/user/$USER"

  mkdir -p "$XDG_CONFIG_HOME" "$XDG_RUNTIME_DIR"
  ```

- Run
  ```bash
  xplr
  ```