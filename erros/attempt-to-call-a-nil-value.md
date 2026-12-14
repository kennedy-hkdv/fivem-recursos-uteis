# FiveM: attempt to call a nil value

🇺🇸 [Read in English](en/attempt-to-call-a-nil-value.md)

**Mensagem no console/tela:**

```
SCRIPT ERROR: attempt to call a nil value (global 'MinhaFuncao')
```

## O que significa
O script tentou chamar uma função que não existe naquele momento ou naquele lado.

## Como corrigir
- Confira o nome, incluindo maiúsculas.
- Uma função do `server` não existe no `client`, e o contrário também vale. Algumas natives são de um lado só.
- Uma função `local` precisa ser declarada **antes** de ser usada:

```lua
local function saudar() print('oi') end
saudar()
```

- Se a função vem de outro arquivo, carregue esse arquivo primeiro no `fxmanifest.lua`:

```lua
shared_scripts { 'config.lua', 'utils.lua' }
```

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
