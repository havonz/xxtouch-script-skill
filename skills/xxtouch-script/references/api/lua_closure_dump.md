# lua_closure_dump and app.eval

**The `-- @xxt.portable` marker requires XXTouch versions after 20261128 on the encryption side.** Earlier compilers treat it as an ordinary comment. Devices that already support v4-encrypted scripts can run scripts produced with the marker; this date does not change the availability of `lua_closure_dump` or `app.eval` themselves.

Put `-- @xxt.portable` on the function definition, immediately after the closing `)` or on the next line before its first statement. A marker before the first statement of a source file covers the functions defined there. For functions passed in from another file, the definition in that file determines whether they can be exported.

## lua_closure_dump

`lua_closure_dump(fn, ...)` returns a binary chunk. Calling the loaded chunk invokes `fn` with the saved arguments followed by any arguments supplied at call time. Mark `fn` and each Lua function you send with it, including functions nested in argument tables. Pass data explicitly because a dump saves function code and omits the values of captured outer locals.

```lua
local function apply(options, value) -- @xxt.portable
    return options.transform(value)
end
local options = {
    transform = function(n) -- @xxt.portable
        return n + 1
    end,
}
local bytes = assert(lua_closure_dump(apply, options))
local run = assert(load(bytes, "=saved callback", "b"))
assert(run(41) == 42)
```

## app.eval

When `callinfo.lua` is a function, `app.eval(callinfo)` dumps it before sending it. Mark that function and any function values sent in `callinfo.args`. Use the callback's `args` parameter for values from the caller. A source string in `callinfo.lua` is sent directly.

## unable to dump given function

With v4 encryption, a Lua callback outside the scope of a `-- @xxt.portable` marker stays protected. Passing it between functions in the same script still works. The runtime reports `unable to dump given function` when an API tries to export it, for example with `string.dump(fn)`, `lua_closure_dump(fn)`, or a function passed as `app.eval`'s `callinfo.lua`.

Find the definition of the function being exported, including in another source file. Add the marker immediately after its parameter list if the definition is not already covered. Then regenerate the encrypted file with XXTouch versions after 20261128. An earlier compiler accepts the comment without changing how it encrypts the function.

For a function nested in a table, `table.deep_dump(t, {dump_function = true})` catches the dump error and saves a string in its place. If the table reloads but its callback field is a string, check that callback's definition as well. [Table serialization](table.serialization.md)
