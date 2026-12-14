# FiveM: license key error (sv_licenseKey)

🇧🇷 [Ler em português](../chave-de-licenca-sv-licensekey.md)

**Console / screen message:**

```
This server does not have a license key specified
```

## How to fix
1. Create or copy the key at [portal.cfx.re](https://portal.cfx.re) (formerly Keymaster).
2. Add it to `server.cfg`, on one line with no stray spaces:

```cfg
sv_licenseKey "YOUR_KEY"
```

3. On a hosting provider, check whether the panel has its own field for the key.
4. Restart the server.

> Never publish your key on GitHub, in screenshots or in videos.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
