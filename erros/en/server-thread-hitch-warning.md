# FiveM: server thread hitch warning (server lag)

🇧🇷 [Ler em português](../server-thread-hitch-warning.md)

**Console / screen message:**

```
server thread hitch warning: timer interval of 250 milliseconds
```

## What it means
One pass of the server main thread took that long. Usually a resource is doing heavy work.

## How to find the culprit
In the server console:

```
profiler record 500
profiler view
```

## How to fix
- Never use `while true do` without `Wait`.
- Raise the interval of loops that do not need to run every frame:

```lua
CreateThread(function()
    while true do
        -- periodic task
        Wait(1000)
    end
end)
```

- Avoid database queries inside loops; fetch once and keep the result in memory.
- Update or remove the resource at the top of the profiler.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
