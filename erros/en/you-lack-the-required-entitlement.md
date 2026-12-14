# FiveM: You lack the required entitlement (escrowed script)

🇧🇷 [Ler em português](../you-lack-the-required-entitlement.md)

**Console / screen message:**

```
You lack the required entitlement to use RESOURCE_NAME
```

## What it means
The resource is protected (Asset Escrow) and the server key does not belong to the Cfx.re account that is entitled to use it.

## How to fix
1. Sign in to [portal.cfx.re](https://portal.cfx.re) with the account that bought the script and check that it appears in your assets.
2. Check that `sv_licenseKey` was generated **on that same account**.
3. If the purchase is on another account, look at the transfer option in the portal and read the conditions first, as there are limits.
4. Upload the files again without changing the protected ones and restart the server.

> Do not use "cracked" versions: they are illegal and may contain backdoors.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
