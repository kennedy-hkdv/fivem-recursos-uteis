# FiveM: No such export in resource

🇧🇷 [Ler em português](../no-such-export.md)

**Console / screen message:**

```
SCRIPT ERROR: No such export NAME in resource RESOURCE
```

## Common causes
- The resource that owns the export did not start, or starts **after** the one calling it.
- The export name is wrong (case matters).
- The export is on the `server` and was called from the `client`, or the other way round.
- oxmysql: the source code was downloaded instead of the built release.

## How to fix
1. Put the dependency's `ensure` higher in `server.cfg`.
2. Declare it in `fxmanifest.lua`:

```lua
dependencies { 'oxmysql' }
```

3. Check the name in the resource that provides it:

```lua
exports('myFunction', function() return true end)
-- in another resource:
exports['resource_name']:myFunction()
```

## Sources

- [oxmysql: common issues](https://overextended.dev/oxmysql/issues)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
