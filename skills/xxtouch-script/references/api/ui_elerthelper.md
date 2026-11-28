# ui_elerthelper

`ui_elerthelper.setRules(rules)` saves rules for the UI element alert service. `ui_elerthelper.enable(rules)` also enables the service. Both use tables for `conditions` and `actions`. Use `actions.log = true` for default logging. For a custom log function, mark its definition so the service can reload it, and read the title from the supplied `alert`.

The [`-- @xxt.portable` marker](lua_closure_dump.md) requires XXTouch versions after 20261128 on the encryption side.

```lua
local ui_elerthelper = require("ui_elerthelper")
ui_elerthelper.setRules({
    {
        conditions = {title = ui_elerthelper.eq("Test complete")},
        actions = {
            log = function(alert) -- @xxt.portable
                sys.log(alert.title)
            end,
        },
    },
})
```
