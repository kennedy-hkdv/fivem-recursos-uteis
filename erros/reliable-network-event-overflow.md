# FiveM: Reliable network event overflow (kick)

🇺🇸 [Read in English](en/reliable-network-event-overflow.md)

**Mensagem no console/tela:**

```
Reliable network event overflow
```

## O que significa
Há eventos de rede demais entre client e server, geralmente por `TriggerServerEvent` ou `TriggerClientEvent` dentro de um loop.

## Como corrigir
Envie somente quando o valor **mudar**:

```lua
CreateThread(function()
    local ultimo
    while true do
        local armado = IsPedArmed(PlayerPedId(), 7)
        if armado ~= ultimo then
            ultimo = armado
            TriggerServerEvent('meu:armado', armado)
        end
        Wait(500)
    end
end)
```

Para muitos dados de uma vez, use o evento latente:

```lua
TriggerLatentServerEvent('meu:dadosGrandes', 50000, dados)
```

**Jogador:** se acontece em um só servidor, avise a administração.

## Fontes

- [FiveM Docs: disparando eventos](https://docs.fivem.net/docs/scripting-manual/working-with-events/triggering-events/)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
