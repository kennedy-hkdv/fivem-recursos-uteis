# FiveM: Failed to load script / 'end' expected (syntax error)

🇧🇷 [Ler em português](../erro-de-sintaxe-failed-to-load-script.md)

**Console / screen message:**

```
Failed to load script server.lua.
```

## What it means
The file does not exist at that path or has a syntax error. The line above usually says which, for example `'end' expected near '<eof>'`.

## How to fix
- Every `if`, `for`, `while` and `function` needs its `end`.
- Every `{`, `(` and quote must be closed.
- In Lua, "not equal" is `~=`, not `!=`.

```lua
RegisterCommand('test', function(source)
    if source ~= 0 then
        print('came from a player')
    end
end)
```

Use a Lua extension in VS Code to catch the error before uploading the file.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
