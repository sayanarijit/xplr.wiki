Here's a list of themes (UI hacks) that you can just copy-paste in your config file.

If you have some themes to add, [please share them here](https://github.com/sayanarijit/xplr/discussions/66).

To start creating your own theme, [visit the UI configuration](https://github.com/sayanarijit/xplr/wiki/UI).


### Newbie

- Author: [@sayanarijit](https://github.com/sayanarijit)

[![imaged284d8b830767ac4.png](https://s3.gifyu.com/images/imaged284d8b830767ac4.png)](https://gifyu.com/image/t0mw)

<details>
<summary><strong>Expand for code</strong></summary>

```yaml
node_types:
  directory:
    meta:
      icon: 
  file:
    meta:
      icon: 
  symlink:
    meta:
      icon: 
```
</details>

### Material Landscape

- Author: [@sayanarijit](https://github.com/sayanarijit)

[![theaming.gif](https://s3.gifyu.com/images/theaming.gif)](https://gifyu.com/image/54o0)

<details>
<summary><strong>Expand for code</strong></summary>

```yaml
general:
  default_ui:
    prefix: ' '
    suffix: ''
  focus_ui:
    prefix: ▸
    suffix: ''
    style:
      fg:
        Rgb: [170, 150, 130]
      bg:
        Rgb: [50, 50, 50]
      add_modifiers: [Bold]
  selection_ui:
    prefix: ' '
    suffix: ''
    style:
      fg:
        Rgb: [70, 70, 70]
      add_modifiers: [Bold, CrossedOut]
  sort_and_filter_ui:
    separator:
      format: " » "
      style:
        add_modifiers: [Bold, Reversed]

layouts:
  custom: {}
  builtin:
    default:
      Vertical:
        config:
          constraints:
            - Length: 2
            - Min: 1
            - Length: 2
        splits:
          - SortAndFilter:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

          - Horizontal:
              config:
                constraints:
                  - Percentage: 20
                  - Percentage: 60
                  - Percentage: 20
              splits:
                - Selection:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [33, 33, 33]
                - Table:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [26, 26, 26]
                - HelpMenu:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [33, 33, 33]
          - InputAndLogs:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]
    no_help:
      Vertical:
        config:
          constraints:
            - Length: 2
            - Min: 1
        splits:
          - SortAndFilter:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

          - Horizontal:
              config:
                constraints:
                  - Percentage: 80
                  - Percentage: 20
              splits:
                - Table:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [26, 26, 26]
                - Selection:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [33, 33, 33]
          - InputAndLogs:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

    no_selection:
      Vertical:
        config:
          constraints:
            - Length: 2
            - Min: 1
            - Length: 2
        splits:
          - SortAndFilter:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

          - Horizontal:
              config:
                constraints:
                  - Percentage: 80
                  - Percentage: 20
              splits:
                - Table:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [26, 26, 26]
                - HelpMenu:
                    title:
                      style:
                        bg:
                          Rgb: [170, 150, 130]
                        fg:
                          Rgb: [40, 40, 40]
                        add_modifiers: [Bold]
                    style:
                      fg:
                        Rgb: [170, 150, 130]
                      bg:
                        Rgb: [33, 33, 33]
          - InputAndLogs:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

    no_help_no_selection:
      Vertical:
        config:
          constraints:
            - Length: 2
            - Min: 1
            - Length: 2
        splits:
          - SortAndFilter:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

          - Table:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [26, 26, 26]

          - InputAndLogs:
              title:
                style:
                  bg:
                    Rgb: [170, 150, 130]
                  fg:
                    Rgb: [40, 40, 40]
                  add_modifiers: [Bold]
              style:
                fg:
                  Rgb: [170, 150, 130]
                bg:
                  Rgb: [33, 33, 33]

node_types:
  directory:
    meta:
      icon: 
  file:
    meta:
      icon: 
  symlink:
    meta:
      icon: 
  extension:
    lock:
      meta:
        icon: 🔒
    md:
      meta:
        icon: 
    toml:
      meta:
        icon: 
    rs:
      meta:
        icon: 🦀
    elm:
      meta:
        icon: 
    java:
      meta:
        icon: ♨
    kt:
      meta:
        icon: 🅺
    lua:
      meta:
        icon: 🌙
    nix:
      meta:
        icon: ❄️
    js:
      meta:
        icon: 
    py:
      meta:
        icon: 🐍
    txt:
      meta:
        icon: 
    csv:
      meta:
        icon: 
    xlsx:
      meta:
        icon: 
    odf:
      meta:
        icon: 
    yml:
      meta:
        icon: ⚙
    yaml:
      meta:
        icon: ⚙
  special:
    docker-compose.yml:
      meta:
        icon: 🐳
    .git:
      meta:
        icon: 
    node_modules:
      meta:
        icon: 
```
</details>


#### Related: [Explore the key binding hacks](https://github.com/sayanarijit/xplr/wiki/Hacks)

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)