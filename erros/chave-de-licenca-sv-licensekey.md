# FiveM: erro de chave de licença (sv_licenseKey)

🇺🇸 [Read in English](en/chave-de-licenca-sv-licensekey.md)

**Mensagem no console/tela:**

```
This server does not have a license key specified
```

## Como corrigir
1. Gere ou copie a chave em [portal.cfx.re](https://portal.cfx.re) (o antigo Keymaster).
2. Coloque no `server.cfg`, em uma linha e sem espaços sobrando:

```cfg
sv_licenseKey "SUA_CHAVE"
```

3. Em hospedagem, verifique se o painel tem um campo próprio para a chave.
4. Reinicie o servidor.

> Nunca publique sua chave no GitHub, em prints ou em vídeos.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
