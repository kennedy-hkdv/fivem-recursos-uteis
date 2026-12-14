# FiveM: attempt to call a nil value

🇧🇷 [Ler em português](../attempt-to-call-a-nil-value.md)

**Console / screen message:**

```
SCRIPT ERROR: attempt to call a nil value (global 'MyFunction')
```

## What it means
The script tried to call a function that does not exist at that moment or on that side.

## How to fix
- Check the name, including capital letters.
- A `server` function does not exist on the `client`, and vice versa. Some natives are one-sided.
- A `local` function must be declared **before** it is used:

```lua
local function greet() print('hi') end
greet()
```

- If the function comes from another file, load that file first in `fxmanifest.lua`:

```lua
shared_scripts { 'config.lua', 'utils.lua' }
```

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
