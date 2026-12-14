# FiveM: Couldn't start resource / Could not find dependency

🇧🇷 [Ler em português](../couldnt-start-resource.md)

**Console / screen message:**

```
Couldn't start resource NAME
Could not find dependency ox_lib for resource NAME
```

## How to diagnose
**Read the lines above** the error: the real reason is usually there.

## Checklist
- `fxmanifest.lua` is directly inside the resource folder (GitHub zips often add an extra folder such as `resource-main`).
- The folder name matches the one in `ensure`.
- The dependency named is installed and started first.
- The manifest has `fx_version` and `game`:

```lua
fx_version 'cerulean'
game 'gta5'

server_script 'server.lua'
client_script 'client.lua'
```

- Every file listed in the manifest exists.

Then run `refresh` and `ensure NAME` in the console.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
