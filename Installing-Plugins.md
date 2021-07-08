## Built-in plugins
LunarVim comes bundled with a small set of default plugins.  To enable a plugin, add an entry for it in your personal configuration file.
```
-- ~/.config/nvim/lv-config.lua
O.plugin.dashboard.active = true
```

The following is a list of available plugins.  Some plugins may require you to set your own keybindings.  Check the github project page for each plugin to learn exactly what configuration options are available.  The built-in plugins are defined in ~/.config/nvim/lua/default-config.lua
 
```
    dashboard = { active = false },
    colorizer = { active = false },
    zen = { active = false },
    ts_playground = { active = false },
    ts_context_commentstring = { active = false },
    telescope_fzy = { active = false },
    telescope_project = { active = false },
    indent_line = { active = false },
    symbol_outline = { active = false },
    debug = { active = false },
    dap_install = { active = false },
    lazygit = { active = false },
    lush = { active = false },
    diffview = { active = false },

```

## User-defined plugins

If you'd like to install plugins that aren't bundled with LunarVim, define them in your personal configuration file. Any plugins you want to use should be defined in lv-config.lua using the user_plugins table.

```
# lv-config.lua
# Other, user-defined plugins will be another entry in this table
O.user_plugins = {{"folke/tokyonight.nvim"}}
```

## Example plugins

We've provided some example configuration of plugins [here](https://github.com/ChristianChiarulli/LunarVim/wiki/Example-plugin-configurations)
