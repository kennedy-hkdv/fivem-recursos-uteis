# FiveM: You lack the required entitlement (script com escrow)

🇺🇸 [Read in English](en/you-lack-the-required-entitlement.md)

**Mensagem no console/tela:**

```
You lack the required entitlement to use NOME_DO_RECURSO
```

## O que significa
O recurso é protegido (Asset Escrow) e a chave do servidor não é da conta Cfx.re que tem o direito de uso.

## Como corrigir
1. Entre em [portal.cfx.re](https://portal.cfx.re) com a conta que comprou o script e confira se ele aparece nos seus assets.
2. Confira se o `sv_licenseKey` foi gerado **nessa mesma conta**.
3. Se a compra está em outra conta, veja a opção de transferência no portal e leia as condições antes, pois há limitações.
4. Envie os arquivos novamente sem alterar os protegidos e reinicie o servidor.

> Não use versões "crackeadas": além de ilegais, podem conter backdoor.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
