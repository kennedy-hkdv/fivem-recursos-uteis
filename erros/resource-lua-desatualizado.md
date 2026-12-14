# FiveM: __resource.lua antigo / sem fx_version

🇺🇸 [Read in English](en/resource-lua-desatualizado.md)

**Mensagem no console/tela:**

```
Resource NOME does not specify an `fx_version` in fxmanifest.lua.
```

## Como corrigir
Scripts antigos usam `__resource.lua`. Renomeie para `fxmanifest.lua` e troque `resource_manifest_version` por:

```lua
fx_version 'cerulean'
game 'gta5'
```

Depois rode `refresh` e `ensure NOME`.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
