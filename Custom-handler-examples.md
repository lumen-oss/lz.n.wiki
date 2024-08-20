## Recipe

Writing a custom `lz.n.Handler` boils down to the following recipe:

- Declare a `lz.n.PluginSpec` field that will be used to configure how the handler lazy-loads a plugin.
- Keep track of plugins that have such a field, with the `add` function.
- Provide a way for `lz.n` to check if a plugin is pending to be lazy-loaded by this handler, with the `lookup` function.
- Implement the lazy-loading logic.
- Provide a way for `lz.n` to remove a plugin from the handler if it has been loaded.

> [!TIP]
>
> To minimise a handler's impact on startup time, the `add` function should do as little as possible, i.e.
> 
> - Check if a plugin has a matching field.
> - If so, update the handler's state.
>
> Defer any other logic to when the plugin is loaded.

## Examples 

The following examples are out of scope for `lz.n`, but are listed here for documentation purposes.
Feel free to use them in your configs.

### Auto-load when `require`ing a module.

This is adapted from [#25](https://github.com/nvim-neorocks/lz.n/discussions/25).

> [!WARNING]
> 
> If you're using Neovim's built-in loading mechanism, [`lz-n-auto-require`](https://github.com/horriblename/lzn-auto-require)
> is probably better suited for this use case.
>
> This example is brittle, as a plugin may add, remove or rename top-level modules after an update.

```lua
---@class lz.n.ReqPluginSpec: lz.n.PluginSpec
---@field on_require string[]

---@class lz.n.ReqPlugin: lz.n.Plugin
---@field on_require string[]

---@type table<string, lz.n.ReqPlugin>
local pending = {}

---@type lz.n.Handler
local M = {
    spec_field = "on_require",
    ---@param plugin lz.n.ReqPlugin
    add = function(plugin)
        if not plugin.on_require then
            return
        end
        pending[plugin.name] = plugin
    end,
    ---@param name string
    del = function(name)
        pending[name] = nil
    end,
    lookup = function(name)
        return pending[name]
    end,
}

local trigger_load = require("lz.n").trigger_load

-- How we search for and load our plugins.
---@param mod_path string
---@return boolean
local function call(mod_path)
    ---@type lz.n.ReqPlugin[]
    local plugins = vim.iter(pending):fold(
        {},
        ---@param acc lz.n.ReqPlugin[]
        ---@param plugin lz.n.ReqPlugin
        function(acc, _, plugin)
            local on_req = plugin.on_require
            ---@type string[]
            local mod_paths = {}
            if type(on_req) == "table" then
                ---@cast on_req string[]
                mod_paths = on_req
            elseif type(on_req) == "string" then
                mod_paths = { on_req }
            end
            local has_mod = vim.iter(mod_paths):any(function(path)
                return vim.startswith(mod_path, path)
            end)
            if has_mod then
                table.insert(acc, plugin)
            end
            return acc
        end
    )
    if not vim.tbl_isempty(plugins) then
        trigger_load(plugins)
        return true
    end
    return false
end

--- Override `require` to search for plugins to lazy-load.
local oldrequire = require
require("_G").require = function(mod_path)
    local ok, value = pcall(oldrequire, mod_path)
    if ok then
        return value
    end
    package.loaded[mod_path] = nil
    if call(mod_path) == true then
        return oldrequire(mod_path)
    end
    error(value)
end

return M
```

After registering the handler, you can then use it like this:

```lua
require("lz.n").load({
    "plenary.nvim",
    -- top-level module
    on_require = {"plenary"}
})
```