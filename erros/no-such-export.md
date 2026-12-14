# FiveM: No such export in resource

🇺🇸 [Read in English](en/no-such-export.md)

**Mensagem no console/tela:**

```
SCRIPT ERROR: No such export NOME in resource RECURSO
```

## Causas comuns
- O recurso dono do export não iniciou, ou inicia **depois** de quem o chama.
- O nome do export está errado (maiúsculas contam).
- O export é do `server` e foi chamado no `client`, ou o contrário.
- No oxmysql: foi baixado o código-fonte em vez da versão pronta (release).

## Como corrigir
1. Coloque o `ensure` da dependência acima no `server.cfg`.
2. Declare a dependência no `fxmanifest.lua`:

```lua
dependencies { 'oxmysql' }
```

3. Confira o nome no recurso de origem:

```lua
exports('minhaFuncao', function() return true end)
-- em outro recurso:
exports['nome_do_recurso']:minhaFuncao()
```

## Fontes

- [oxmysql: problemas comuns](https://overextended.dev/oxmysql/issues)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
