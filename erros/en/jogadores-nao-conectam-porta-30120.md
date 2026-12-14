# FiveM: players can't connect (port 30120)

🇧🇷 [Ler em português](../jogadores-nao-conectam-porta-30120.md)

**Console / screen message:**

```
Failed to connect to server / connection timed out
```

## Checklist
- The server is running with no errors in the console.
- `server.cfg` has both endpoints:

```cfg
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"
```

- Port 30120 is open for **TCP and UDP** in the firewall (and forwarded on the router if hosted at home).
- No other program (or another copy of the server) is using the port.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
