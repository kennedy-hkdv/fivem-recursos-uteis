# FiveM: event was not safe for net

🇧🇷 [Ler em português](../event-was-not-safe-for-net.md)

**Console / screen message:**

```
event EVENT_NAME was not safe for net
```

## What it means
An event crossed the network (client ↔ server), but the receiving side did not register it as a network event.

## How to fix
On the **receiving** side:

```lua
RegisterNetEvent('shop:buy', function(item)
    local src = source
end)
```

`AddEventHandler` alone only works for events on the same side.

## Security warning
Any client can trigger a server network event. Validate everything on the server:

```lua
local SHOP = vector3(25.7, -1347.3, 29.5)
local PRICES = { water = 10, bread = 8 }

RegisterNetEvent('shop:buy', function(item)
    local src = source
    local price = PRICES[item]
    if not price then return end
    if #(GetEntityCoords(GetPlayerPed(src)) - SHOP) > 5.0 then return end
    -- check the money and give the item here, on the server
end)
```

## Sources

- [FiveM Docs: event security](https://docs.fivem.net/developers/server-security)
- [FiveM Docs: triggering events](https://docs.fivem.net/docs/scripting-manual/working-with-events/triggering-events/)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
