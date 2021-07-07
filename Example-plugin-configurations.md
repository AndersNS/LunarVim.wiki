# Table of contents

- [Usage](#usage)
- [TrueZen](#truezen)
- [Hop](#hop)
- [Nvim-lastplace](#nvim-lastplace)
- [Lightspeed](#lightspeed)

## Usage

These example configurations are meant to be placed inside lv-config.lua using the custom_plugins table.

```bash
# lv-config.lua
# Other, user-defined plugins will be entries in the custom_plugins table
O.custom_plugins = {{<Git Repository>}, {<Another Git Repository>}, {<...etc>}}
O.custom_plugins = {{"folke/tokyonight.nvim"}}
```

## [TrueZen](https://github.com/Pocco81/TrueZen.nvim)

### TrueZen Packer declaration

```lua
-- ~/.config/nvim/lv-config.lua

{ 
    "Pocco81/TrueZen.nvim",
    cmd = {"TZAtaraxis","TZMinimalist", "TZFocus"},
    config = function()
        require("lv-zen").config()  -- ~/.config/nvim/lua/lv-zen/init.lua
        end
}

```

### TrueZen configuration

```lua
-- ~/.config/nvim/lua/lv-zen/init.lua

local M = {}
M.config = function()
    require('true-zen').setup({
            ui = {
            bottom = {
            laststatus = 0,
            ruler = false,
            showmode = false,
            showcmd = false,
            cmdheight = 1,
            },
            top = {
            showtabline = 0,
            },
            left = {
            number = false,
            relativenumber = false,
            signcolumn = "no",
            },
            },
            modes = {
            ataraxis = {
            left_padding = 5,
            right_padding = 5,
            top_padding = 1,
            bottom_padding = 1,
            ideal_writing_area_width = 0,
            just_do_it_for_me = false,
            keep_default_fold_fillchars = true,
            custome_bg = "",
            bg_configuration = true,
            affected_higroups = {
                NonText = {},
                FoldColumn = {},
                ColorColumn = {},
                VertSplit = {},
                StatusLine = {},
                StatusLineNC = {},
                SignColumn = {}
            }
            },
            focus = {
                margin_of_error = 5,
                focus_method = "experimental"
            },
            },
            integrations = {
                vim_gitgutter = false,
                galaxyline = true,
                tmux = false,
                gitsigns = false,
                nvim_bufferline = false,
                limelight = false,
                vim_airline = false,
                vim_powerline = false,
                vim_signify = false,
                express_line = false,
            },
            misc = {
                on_off_commands = false,
                ui_elements_commands = false,
                cursor_by_mode = false,
            }
    })
end
return M
```

## [Hop](https://github.com/phaazon/hop.nvim)

Allows you to jump anywhere in a document with as few keystrokes as possible.

### Hop Packer declaration

```lua
-- ~/.config/nvim/lv-config.lua

{
    "phaazon/hop.nvim",
    event = "BufRead",
    config = function()
        require("lv-hop").config()
        end
}

```

### Hop configuration

```lua
-- ~/.config/nvim/lua/lv-hop/init.lua

local M = {}

M.config = function()
    require("hop").setup()
    vim.api.nvim_set_keymap("n", "s", ":HopChar2<cr>", { silent = true })
    vim.api.nvim_set_keymap("n", "S", ":HopWord<cr>", { silent = true })
    end

    return M

```

## [Nvim-lastplace](https://github.com/ethanholz/nvim-lastplace)

Intelligently reopen files at your last edit position.

### Nvim-lastplace declaration and configs

```lua
{
    "ethanholz/nvim-lastplace",
    event = "BufRead"
        config = function()
        require'nvim-lastplace'.setup {
            lastplace_ignore_buftype = {"quickfix", "nofile", "help"},
            lastplace_ignore_filetype = {
                "gitcommit", "gitrebase", "svn", "hgcommit"
            },
            lastplace_open_folds = true
        }
    end,

}
```

## [Lightspeed](https://github.com/ggandor/lightspeed.nvim)
Quick and efficient file navigation

### Lightspeed declaration and configs

```lua
{
    "ggandor/lightspeed.nvim",
        config = function()
            local ops = { mode = "o" },
            wk.register({ ["z"] = "Light speed", ["Z"] = "Light speed bwd" }, ops)
        end
}
```
