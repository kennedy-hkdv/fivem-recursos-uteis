# 🛠️ Common FiveM errors and how to fix them

🇧🇷 [Versão em português](../README.md)

Can't find your error? [Report it here](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues/new) (remove license keys, passwords, IPs and tokens first).

Search (Ctrl+F) for the message you got.

| Message | Fix |
| --- | --- |
| `SCRIPT ERROR: @resource/server/main.lua:73: attempt to index a nil value (global 'ESX')` | [FiveM: attempt to index a nil value (ESX / QBCore)](attempt-to-index-a-nil-value.md) |
| `SCRIPT ERROR: No such export NAME in resource RESOURCE` | [FiveM: No such export in resource](no-such-export.md) |
| `event EVENT_NAME was not safe for net` | [FiveM: event was not safe for net](event-was-not-safe-for-net.md) |
| `server thread hitch warning: timer interval of 250 milliseconds` | [FiveM: server thread hitch warning (server lag)](server-thread-hitch-warning.md) |
| `Couldn't start resource NAME` | [FiveM: Couldn't start resource / Could not find dependency](couldnt-start-resource.md) |
| `You lack the required entitlement to use RESOURCE_NAME` | [FiveM: You lack the required entitlement (escrowed script)](you-lack-the-required-entitlement.md) |
| `This server does not have a license key specified` | [FiveM: license key error (sv_licenseKey)](chave-de-licenca-sv-licensekey.md) |
| `Unable to establish a connection to the database` | [FiveM: oxmysql unable to establish a connection to the database](oxmysql-unable-to-establish-connection.md) |
| `Reliable network event overflow` | [FiveM: Reliable network event overflow (kick)](reliable-network-event-overflow.md) |
| `The requested NUI callback was forbidden.` | [FiveM: mouse stuck in NUI or callback not responding (403 / 404)](nui-travada-ou-callback-nao-responde.md) |
| `Error loading component xyz.dll` | [FiveM won't start: player errors (DLL, splash screen, ROS, adhesive)](erros-do-jogador-cliente.md) |
| `SCRIPT ERROR: attempt to call a nil value (global 'MyFunction')` | [FiveM: attempt to call a nil value](attempt-to-call-a-nil-value.md) |
| `Failed to load script server.lua.` | [FiveM: Failed to load script / 'end' expected (syntax error)](erro-de-sintaxe-failed-to-load-script.md) |
| `` Resource NAME does not specify an `fx_version` in fxmanifest.lua. `` | [FiveM: old __resource.lua / missing fx_version](resource-lua-desatualizado.md) |
| `Table 'mydb.users' doesn't exist` | [FiveM: Table doesn't exist (SQL not imported)](tabela-nao-existe-no-banco.md) |
| `RAGE error: ERR_GFX_D3D_INIT` | [FiveM: ERR_GFX_D3D_INIT](err-gfx-d3d-init.md) |
| `Failed to connect to server / connection timed out` | [FiveM: players can't connect (port 30120)](jogadores-nao-conectam-porta-30120.md) |

> Built from documentation (where cited) and common community practice. The fixes have not all been tested on a live server, so back up before changing yours.

[🏠 Home](../../README.md)
