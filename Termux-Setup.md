[![xplr-termuxfd3c398d3cf4bcbc.md.jpg](https://s3.gifyu.com/images/xplr-termuxfd3c398d3cf4bcbc.md.jpg)](https://gifyu.com/image/tF2D)

> Please note that there's probably a lot of things to improve for fully compatible Termux support. If you really would like to get first-class termux support, [just let me know](https://github.com/sayanarijit/xplr/discussions).

- Install build dependencies
  ```bash
  pkg install rustc cargo make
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
  export XDG_CONFIG_HOME="$PWD/storage/.config"
  export XDG_RUNTIME_DIR="$PWD/storage/run"

  mkdir -p "$XDG_CONFIG_HOME" "$XDG_RUNTIME_DIR"
  ```

- Run
  ```bash
  ~/.cargo/bin/xplr
  ```

#### Back to: [Quickstart](https://github.com/sayanarijit/xplr/wiki/Quickstart)