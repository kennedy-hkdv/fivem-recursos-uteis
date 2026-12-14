# FiveM: event was not safe for net

🇺🇸 [Read in English](en/event-was-not-safe-for-net.md)

**Mensagem no console/tela:**

```
event NOME_DO_EVENTO was not safe for net
```

## O que significa
Um evento atravessou a rede (client ↔ server), mas o lado que recebe não o registrou como evento de rede.

## Como corrigir
No lado **que recebe**:

```lua
RegisterNetEvent('loja:comprar', function(item)
    local src = source
end)
```

`AddEventHandler` sozinho só serve para eventos do mesmo lado.

## Atenção à segurança
Qualquer cliente pode disparar um evento de rede do servidor. Valide tudo no servidor:

```lua
local LOJA = vector3(25.7, -1347.3, 29.5)
local PRECOS = { agua = 10, pao = 8 }

RegisterNetEvent('loja:comprar', function(item)
    local src = source
    local preco = PRECOS[item]
    if not preco then return end
    if #(GetEntityCoords(GetPlayerPed(src)) - LOJA) > 5.0 then return end
    -- confira o dinheiro e entregue o item aqui, no servidor
end)
```

## Fontes

- [FiveM Docs: segurança de eventos](https://docs.fivem.net/developers/server-security)
- [FiveM Docs: disparando eventos](https://docs.fivem.net/docs/scripting-manual/working-with-events/triggering-events/)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
