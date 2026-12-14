# FiveM: server thread hitch warning (lag no servidor)

🇺🇸 [Read in English](en/server-thread-hitch-warning.md)

**Mensagem no console/tela:**

```
server thread hitch warning: timer interval of 250 milliseconds
```

## O que significa
Uma volta da thread principal do servidor demorou esse tempo. Normalmente é um recurso fazendo trabalho pesado.

## Como descobrir o culpado
No console do servidor:

```
profiler record 500
profiler view
```

## Como corrigir
- Nunca use `while true do` sem `Wait`.
- Aumente o intervalo de loops que não precisam rodar a cada frame:

```lua
CreateThread(function()
    while true do
        -- tarefa periódica
        Wait(1000)
    end
end)
```

- Evite consultas ao banco dentro de loops; busque uma vez e guarde em memória.
- Atualize ou remova o recurso que aparece no topo do profiler.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
