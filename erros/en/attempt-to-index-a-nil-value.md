# FiveM: attempt to index a nil value (ESX / QBCore)

🇧🇷 [Ler em português](../attempt-to-index-a-nil-value.md)

**Console / screen message:**

```
SCRIPT ERROR: @resource/server/main.lua:73: attempt to index a nil value (global 'ESX')
```

## What it means
The script tried to read a field of something that does not exist (`nil`). The message gives the **file**, the **line** and often the **name** of the variable.

## How to fix
**1. If the name is `ESX` or `QBCore`**, the framework object was not loaded in that file:

```lua
-- ESX
local ESX = exports['es_extended']:getSharedObject()

-- QBCore
local QBCore = exports['qb-core']:GetCoreObject()
```

**2. Check the start order in `server.cfg`** (dependencies first):

```cfg
ensure oxmysql
ensure es_extended   # or qb-core
ensure my_resource
```

**3. If it is player data**, check it before using it:

```lua
local xPlayer = ESX.GetPlayerFromId(source)
if not xPlayer then return end
```

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
