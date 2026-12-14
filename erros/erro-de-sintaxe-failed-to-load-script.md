# FiveM: Failed to load script / 'end' expected (erro de sintaxe)

🇺🇸 [Read in English](en/erro-de-sintaxe-failed-to-load-script.md)

**Mensagem no console/tela:**

```
Failed to load script server.lua.
```

## O que significa
O arquivo não existe no caminho informado ou tem erro de sintaxe. A linha acima costuma dizer qual, como `'end' expected near '<eof>'`.

## Como corrigir
- Todo `if`, `for`, `while` e `function` precisa do seu `end`.
- Todo `{`, `(` e aspas precisa ser fechado.
- Em Lua, "diferente" é `~=`, não `!=`.

```lua
RegisterCommand('teste', function(source)
    if source ~= 0 then
        print('veio de um jogador')
    end
end)
```

Use a extensão Lua no VS Code para achar o erro antes de subir o arquivo.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
