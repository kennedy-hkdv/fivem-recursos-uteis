# FiveM: mouse stuck in NUI or callback not responding (403 / 404)

🇧🇷 [Ler em português](../nui-travada-ou-callback-nao-responde.md)

**Console / screen message:**

```
The requested NUI callback was forbidden.
```

## Mouse or keyboard stuck
Release focus when closing and when the resource stops:

```lua
RegisterNUICallback('close', function(_, cb)
    SetNuiFocus(false, false)
    cb({ ok = true })
end)

AddEventHandler('onResourceStop', function(res)
    if res == GetCurrentResourceName() then SetNuiFocus(false, false) end
end)
```

Always call `cb`, otherwise the `fetch` in the interface never gets an answer.

## 403 or 404 when calling another resource's callback
Strict mode only accepts calls from the resource's own NUI.

| Version | Strict mode | Blocked response |
| --- | --- | --- |
| FiveM for GTAV Enhanced | on by default | HTTP 403 (nothing in the console; check the Network tab) |
| FiveM Legacy | off by default | HTTP 404 and a console warning |

**Recommended fix:** turn the logic into an `export` in the owning resource and add a relay callback in the resource that has the interface. Turning it off with `nui_callback_strict_mode 'false'` in the manifest works but lowers protection.

## Sources

- [FiveM Docs: NUI callbacks](https://docs.fivem.net/docs/scripting-manual/nui-development/nui-callbacks/)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
