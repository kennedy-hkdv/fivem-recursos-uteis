# FiveM: Couldn't start resource / Could not find dependency

🇺🇸 [Read in English](en/couldnt-start-resource.md)

**Mensagem no console/tela:**

```
Couldn't start resource NOME
Could not find dependency ox_lib for resource NOME
```

## Como diagnosticar
**Leia as linhas acima** do erro: o motivo real costuma estar nelas.

## Checklist
- O `fxmanifest.lua` está direto na pasta do recurso (zips do GitHub costumam criar uma pasta extra, como `recurso-main`).
- O nome da pasta é igual ao do `ensure`.
- A dependência citada está instalada e é iniciada antes.
- O manifesto tem `fx_version` e `game`:

```lua
fx_version 'cerulean'
game 'gta5'

server_script 'server.lua'
client_script 'client.lua'
```

- Todo arquivo listado no manifesto existe.

Depois rode `refresh` e `ensure NOME` no console.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
