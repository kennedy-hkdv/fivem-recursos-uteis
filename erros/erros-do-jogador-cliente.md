# FiveM não abre: erros do jogador (DLL, splash, ROS, adhesive)

🇺🇸 [Read in English](en/erros-do-jogador-cliente.md)

**Mensagem no console/tela:**

```
Error loading component xyz.dll
Entry Point Not Found
Error generating ROS entitlement token
```

| Problema | O que fazer |
| --- | --- |
| Error loading component `xyz.dll` | Apague `caches.xml` na pasta de dados do FiveM. Se não existir, apague a pasta de dados e abra o FiveM de novo |
| Error loading component `adhesive.dll` | Atualize o Windows (no Windows 10, versão 1703 ou mais nova) |
| Entry Point Not Found | Se existirem em `C:\Windows\system32`, apague `v8.dll`, `v8_libbase.dll` e `v8_libplatform.dll` |
| Tela inicial girando sem parar | Apague `%appdata%\citizenfx\ros_id.dat` e `%localappdata%\digitalentitlements` |
| Moving of xyz.exe failed (err = 32) | Feche os processos do FiveM no Gerenciador de Tarefas |
| Error generating ROS entitlement token | Pode ser o antivírus; abra um chamado no suporte |
| Crash só em um servidor | Teste no servidor oficial de testes (`cfx.re/join/y4lg95`); se funcionar, avise o servidor |

Antes de apagar arquivos, feche o FiveM. Em caso de dúvida, mova para outra pasta em vez de excluir.

## Fontes

- [FiveM Docs: problemas do cliente](https://docs.fivem.net/docs/support/client-issues)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
