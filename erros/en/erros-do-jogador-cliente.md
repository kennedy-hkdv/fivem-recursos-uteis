# FiveM won't start: player errors (DLL, splash screen, ROS, adhesive)

🇧🇷 [Ler em português](../erros-do-jogador-cliente.md)

**Console / screen message:**

```
Error loading component xyz.dll
Entry Point Not Found
Error generating ROS entitlement token
```

| Problem | What to do |
| --- | --- |
| Error loading component `xyz.dll` | Delete `caches.xml` in the FiveM data folder. If it is not there, delete the data folder and open FiveM again |
| Error loading component `adhesive.dll` | Update Windows (on Windows 10, version 1703 or newer) |
| Entry Point Not Found | If present in `C:\Windows\system32`, delete `v8.dll`, `v8_libbase.dll` and `v8_libplatform.dll` |
| Splash screen spinning forever | Delete `%appdata%\citizenfx\ros_id.dat` and `%localappdata%\digitalentitlements` |
| Moving of xyz.exe failed (err = 32) | End the FiveM processes in Task Manager |
| Error generating ROS entitlement token | Can be the antivirus; open a support ticket |
| Crash on one server only | Try the official test server (`cfx.re/join/y4lg95`); if it works, tell that server's staff |

Close FiveM before deleting files. If in doubt, move them to another folder instead.

## Sources

- [FiveM Docs: client issues](https://docs.fivem.net/docs/support/client-issues)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
