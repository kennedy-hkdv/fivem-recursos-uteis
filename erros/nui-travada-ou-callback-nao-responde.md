# FiveM: mouse preso na NUI ou callback que não responde (403 / 404)

🇺🇸 [Read in English](en/nui-travada-ou-callback-nao-responde.md)

**Mensagem no console/tela:**

```
The requested NUI callback was forbidden.
```

## Mouse ou teclado presos
Libere o foco ao fechar e quando o recurso parar:

```lua
RegisterNUICallback('fechar', function(_, cb)
    SetNuiFocus(false, false)
    cb({ ok = true })
end)

AddEventHandler('onResourceStop', function(res)
    if res == GetCurrentResourceName() then SetNuiFocus(false, false) end
end)
```

Sempre chame `cb`, senão o `fetch` da interface fica sem resposta.

## Erro 403 ou 404 ao chamar callback de outro recurso
O modo estrito só aceita chamadas da NUI do próprio recurso.

| Versão | Modo estrito | Resposta bloqueada |
| --- | --- | --- |
| FiveM para GTAV Enhanced | ligado por padrão | HTTP 403 (nada no console; veja a aba Network) |
| FiveM Legacy | desligado por padrão | HTTP 404 e aviso no console |

**Correção recomendada:** transforme a lógica em um `export` no recurso dono e crie um callback intermediário no recurso que tem a interface. Desativar com `nui_callback_strict_mode 'false'` no manifesto funciona, mas reduz a proteção.

## Fontes

- [FiveM Docs: NUI callbacks](https://docs.fivem.net/docs/scripting-manual/nui-development/nui-callbacks/)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
