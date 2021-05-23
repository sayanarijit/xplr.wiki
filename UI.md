The default [configuration](https://github.com/sayanarijit/xplr/blob/main/src/init.lua) comes with a minimal UI setup.

But you can tweak it according to your satisfaction.

* You can customize the builtin [layouts](#layout) or define custom ones.

* You can modify the contents of the table using the `xplr.fn.builtin.fmt_general_table_row_cols_*` lua functions.

  You can use the following variables to customize the table the way to like.

  variable      | type
  ------------- | ------
  parent        | str
  relative_path  | str
  absolute_path  | str
  extension     | str
  is_dir         | bool
  is_file        | bool
  is_symlink     | bool
  is_broken      | bool
  is_readonly    | bool
  mime_essence   | str
  size          | str
  human_size    | str
  index         | int
  relative_index | int
  is_before_focus | bool
  is_after_focus  | bool
  tree          | str
  prefix        | str
  suffix        | str
  is_selected    | bool
  is_focused     | bool
  total         | int
  meta          | dict
  symlink.absolute_path        | str
  symlink.extension        | str
  symlink.is_dir        | bool
  symlink.is_file        | bool
  symlink.is_readonly        | bool
  symlink.mime_essence        | str
  symlink.size        | str
  symlink.human_size        | str
  canonical.absolute_path        | str
  canonical.extension        | str
  canonical.is_dir        | bool
  canonical.is_file        | bool
  canonical.is_readonly        | bool
  canonical.mime_essence        | str
  canonical.size        | str
  canonical.human_size        | str

* You can set the colors by tweaking the `fg` and `bg` fields.
  Example values are: `"Red"`, `"Green"`, `"Blue"`, `{ Rgb = { 100, 100, 100 } }`, `{ Indexed = 10 }` etc.
  [See this](https://docs.rs/tui/0.14.0/tui/style/enum.Color.html).
  You can also tweak the text style for e.g. **bold**, *italic* ***bold and italic***  using different combinations of the `add_modifiers` and `sub_modifiers` fields. [See this](https://docs.rs/xplr/latest/xplr/ui/enum.Modifier.html).

  Example:

  ```lua
  { fg = "Red"
  , bg = "Blue"
  , add_modifiers = { "Bold", "Italic" }
  , sub_modifiers = { "Reversed" }
  }
  ```

* You can set the icon and style of each table row based on the node type (e.g. `directory`, `file`, `symlink`), mime essence (e.g. `text/plain`), extension (e.g. `md`, `rs`), or the special file names (e.g. `Makefile`, `Pipfile`).

  Example:

```lua
xplr.config.node_types.directory = {
  style = {
    fg = "Cyan",
  },
  meta = {
    icon = "",
  },
}

xplr.config.node_types.file = {
  meta = {
    icon = "",
  },
}

xplr.config.node_types.symlink = {
  meta = {
    icon = "",
  },
}

xplr.config.node_types.mime_essence["text/plain"] = {
  meta = {
    icon = "",
  },
}

xplr.config.node_types.mime_essence["text/csv"] = {
  ["text/csv"] = {
    meta = {
      icon = "",
    },
  },
}

xplr.config.node_types.extension["md"] = {
  meta = {
    icon = "",
  },
}

xplr.config.node_types.extension["lock"] = {
  meta = {
    icon = "",
  },
}

xplr.config.node_types.extension["rs"] = {
  rs = {
    meta = {
      icon = "",
    },
  },
}

xplr.config.node_types.special["Cargo.toml"] = {
  meta = {
    icon = "",
  },
}
  ```
  And you get something that looks like

[![image183e1bf41878ab2d.png](https://s3.gifyu.com/images/image183e1bf41878ab2d.png)](https://gifyu.com/image/tunu)

**Note:** UI config follows the priority: `default_ui` -> `node_type` -> `selection_ui` -> `focus_ui`.

i.e. `focus_ui` will inherit properties from `selection_ui` and overwrite them, `selection_ui` will do the same to `node_type` UI and so on.


### Layout

A `layout` is a *named* collection of panels and panel configurations organized in a defined way. A panel can be one of the following

- Nothing
- Table
- InputAndLogs
- Selection
- HelpMenu
- SortAndFilter
- Horizontal (split)
- Vertical (split)

Each panel will take the base UI config from `general.panel_ui` and extend it in the layout config.

`Horizontal` and `Vertical` are special panels that can contain multiple panels in different splits.

Builtin layouts are defined in `layouts.builtin`. The default layout is called `default`. You can define custom layouts in `layouts.custom`.

### Tips

- [See the list of selected themes/UI hacks](https://github.com/sayanarijit/xplr/wiki/Themes)
- Get more icons from
  - [Font Awesome Free's Cheatsheet](https://fontawesome.com/cheatsheet)
  - [Line Awesome](https://icons8.com/line-awesome)
  - [Nerd Font Cheatsheets](https://github.com/just3ws/nerd-font-cheatsheets)
  - [vim-devicons](https://github.com/ryanoasis/vim-devicons/blob/master/plugin/webdevicons.vim)
  - [nvim-web-devicons](https://github.com/kyazdani42/nvim-web-devicons/blob/master/lua/nvim-web-devicons.lua)
  - [lsd icons](https://github.com/Peltoche/lsd/blob/master/src/icon.rs)
  - [starship prompt](https://github.com/starship/starship/blob/master/docs/config/README.md)
- Get more Unicode characters from
  - [Unicode Character Table](https://unicode-table.com)

#### Back to: [Features](https://github.com/sayanarijit/xplr/wiki/Features)