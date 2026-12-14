# FiveM: Reliable network event overflow (kick)

🇧🇷 [Ler em português](../reliable-network-event-overflow.md)

**Console / screen message:**

```
Reliable network event overflow
```

## What it means
Too many network events between client and server, usually `TriggerServerEvent` or `TriggerClientEvent` inside a loop.

## How to fix
Send only when the value **changes**:

```lua
CreateThread(function()
    local last
    while true do
        local armed = IsPedArmed(PlayerPedId(), 7)
        if armed ~= last then
            last = armed
            TriggerServerEvent('my:armed', armed)
        end
        Wait(500)
    end
end)
```

For a lot of data at once, use a latent event:

```lua
TriggerLatentServerEvent('my:bigData', 50000, data)
```

**Players:** if it happens on one server only, tell its staff.

## Sources

- [FiveM Docs: triggering events](https://docs.fivem.net/docs/scripting-manual/working-with-events/triggering-events/)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
