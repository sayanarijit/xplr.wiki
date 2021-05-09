The default [configuration](https://github.com/sayanarijit/xplr/blob/main/src/config.yml) comes with a minimal UI setup.

But you can tweak it according to your satisfaction.

* You can customize the builtin [layouts](#layout) or define custom ones.

* You can modify the contents of the table using the [Handlebars](https://handlebarsjs.com/) template language.
  For example, by default for each node, the following expression gets evaluated

  ```handlebars
  {{{tree}}}{{{prefix}}}{{{meta.icon}}}{{#if (ne meta.icon "")}} {{/if}}{{{relativePath}}}{{#if isDir}}/{{/if}}{{{suffix}}}
  {{#if isSymlink}}-> {{#if isBroken}}×{{else}}{{{symlink.absolutePath}}}{{/if}}{{#if symlink.isDir}}/{{/if}}{{/if}}
  ````
  You can use the following variables to customize the table the way to like.

  variable      | type
  ------------- | ------
  parent        | str
  relativePath  | str
  absolutePath  | str
  extension     | str
  isDir         | bool
  isFile        | bool
  isSymlink     | bool
  isBroken      | bool
  isReadonly    | bool
  mimeEssence   | str
  size          | str
  index         | int
  relativeIndex | int
  isBeforeFocus | bool
  isAfterFocus  | bool
  tree          | str
  prefix        | str
  suffix        | str
  isSelected    | bool
  isFocused     | bool
  total         | int
  meta          | dict
  symlink.absolutePath        | str
  symlink.extension        | str
  symlink.isDir        | bool
  symlink.isFile        | bool
  symlink.isReadonly        | bool
  symlink.mimeEssence        | str
  symlink.size        | str
  canonical.absolutePath        | str
  canonical.extension        | str
  canonical.isDir        | bool
  canonical.isFile        | bool
  canonical.isReadonly        | bool
  canonical.mimeEssence        | str
  canonical.size        | str

* You can set the colors by tweaking the `fg` and `bg` fields.
  Example values are: `Red`, `Green`, `Blue`, `Rgb: [100, 100, 100]`, `Indexed: 10` etc.
  [See this](https://docs.rs/tui/0.14.0/tui/style/enum.Color.html).
  You can also tweak the text style for e.g. **bold**, *italic* ***bold and italic***  using different combinations of the `add_modifiers` and `sub_modifiers` fields. [See this](https://docs.rs/tui/0.14.0/tui/style/struct.Modifier.html).

  Example:

  ```yaml
  fg: Red
  bg: Blue
  add_modifiers: [Bold, Italic]
  sub_modifiers: [Reversed]
  ```

* You can set the icons and style of each table row based on the node type (e.g. `directoty`, `file`, `symlink`), mime essence (e.g. `text/plain`), extension (e.g. `md`, `rs`), or the special file names (e.g. `Makefile`, `Pipfile`).

  Example:

```yaml
node_types:
  directory:
    style:
      fg: Cyan
    meta:
      icon: 
  file:
    meta:
      icon: 
  symlink:
    meta:
      icon: 
  mime_essence:
    text/plain:
      meta:
        icon: 
    text/csv:
      meta:
        icon: 
  extension:
    md:
      meta:
        icon: 
    lock:
      meta:
        icon: 
    rs:
      meta:
        icon: 
  special:
    Cargo.toml:
      meta:
        icon: 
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