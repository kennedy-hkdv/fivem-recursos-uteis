# FiveM: jogadores não conseguem conectar (porta 30120)

🇺🇸 [Read in English](en/jogadores-nao-conectam-porta-30120.md)

**Mensagem no console/tela:**

```
Failed to connect to server / connection timed out
```

## Checklist
- O servidor está ligado e sem erros no console.
- `server.cfg` com os dois endpoints:

```cfg
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"
```

- Porta 30120 liberada em **TCP e UDP** no firewall (e redirecionada no roteador, se for em casa).
- Nenhum outro programa (ou outra cópia do servidor) usando a porta.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
