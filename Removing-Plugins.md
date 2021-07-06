## Removing plugins
To disable a plugin set it's active state to 'false'.

```
-- ~/.config/nvim/lv-config.lua
O.plugin.hop.active = false
-- Or remove the entry from custom_plugins
O.custom_plugins = {}
```

Then run :PackerClean to delete the plugin files.  