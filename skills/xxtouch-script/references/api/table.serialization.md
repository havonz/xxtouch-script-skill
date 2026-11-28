# table.deep_dump / table.load_string

Purpose: Table serialization/load

## Serialize Table
```lua
table_text = table.deep_dump(associative_table, options)
```

### Example
```lua
local s = table.deep_dump({retries = 3})
sys.alert(s)
```

### Parameters
- associative_table
    table, the table to serialize into a string.
- options
    Optional. Omit it for data-only output or set `dump_function = true` in the options table to save functions.

### Returns
- table_text
    string, tree-structured text of the table. This format is not guaranteed to be compatible between versions.

### Notes
Serialization output is not guaranteed to be compatible between versions; output may differ across versions.
Userdata are saved as display text. Functions are also written as strings by default.

### Save functions in a table

Use `{dump_function = true}` or the shorthand `true` as the second argument to include exportable Lua functions. Mark each function at its definition, including those in nested tables. If a function cannot be dumped, its field is saved as a string and cannot be called after loading.

The [`-- @xxt.portable` marker](lua_closure_dump.md) requires XXTouch versions after 20261128 on the encryption side.

```lua
local job = {
    attempts = 2,
    next_attempt = function(previous) -- @xxt.portable
        return previous + 1
    end,
}
local text = table.deep_dump(job, {dump_function = true})
local restored = assert(table.load_string(text))
assert(restored.next_attempt(restored.attempts) == 3)
```

## Load Table from Text
```lua
associative_table = table.load_string(table_text)
```

### Example
```lua
local t = table.load_string[[ {
    a = 1,
    b = 2,
    c = 3,
} ]]
sys.alert(t.b)
```

### Parameters
- table_text
    string, serialized table text. Use the output of `table.deep_dump` to restore tables containing exported functions.

### Returns
- associative_table
    table | nil, returns the table structure on successful load, or `nil` on failure.

### Notes
The loader reconstructs saved Lua functions when the receiving runtime uses the same bytecode dialect. The example passes `attempts` explicitly because a dump omits captured outer local values.
