# FiveM: attempt to index a nil value (ESX / QBCore)

🇺🇸 [Read in English](en/attempt-to-index-a-nil-value.md)

**Mensagem no console/tela:**

```
SCRIPT ERROR: @recurso/server/main.lua:73: attempt to index a nil value (global 'ESX')
```

## O que significa
O script tentou acessar um campo de algo que não existe (`nil`). A mensagem informa o **arquivo**, a **linha** e, muitas vezes, o **nome** da variável.

## Como corrigir
**1. Se o nome for `ESX` ou `QBCore`**, o objeto do framework não foi carregado no arquivo:

```lua
-- ESX
local ESX = exports['es_extended']:getSharedObject()

-- QBCore
local QBCore = exports['qb-core']:GetCoreObject()
```

**2. Garanta a ordem no `server.cfg`** (dependências primeiro):

```cfg
ensure oxmysql
ensure es_extended   # ou qb-core
ensure meu_recurso
```

**3. Se for dado de jogador**, confira antes de usar:

```lua
local xPlayer = ESX.GetPlayerFromId(source)
if not xPlayer then return end
```

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
