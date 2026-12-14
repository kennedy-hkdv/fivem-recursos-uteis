# FiveM: old __resource.lua / missing fx_version

🇧🇷 [Ler em português](../resource-lua-desatualizado.md)

**Console / screen message:**

```
Resource NAME does not specify an `fx_version` in fxmanifest.lua.
```

## How to fix
Old scripts use `__resource.lua`. Rename it to `fxmanifest.lua` and replace `resource_manifest_version` with:

```lua
fx_version 'cerulean'
game 'gta5'
```

Then run `refresh` and `ensure NAME`.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
