# FiveM: oxmysql unable to establish a connection to the database

🇺🇸 [Read in English](en/oxmysql-unable-to-establish-connection.md)

**Mensagem no console/tela:**

```
Unable to establish a connection to the database
```

## Causas comuns
- Usuário, senha, host ou nome do banco errados.
- MySQL/MariaDB desligado.
- Senha com caracteres reservados (`; , / ? : @ & = + $ #`).

## Como corrigir
No `server.cfg`, **antes** do `ensure oxmysql`:

```cfg
set mysql_connection_string "mysql://usuario:senha@localhost/meubanco?charset=utf8mb4"
```

Se a senha tiver caracteres reservados, use o formato com ponto e vírgula:

```cfg
set mysql_connection_string "host=localhost;user=usuario;password=senha;database=meubanco"
```

Nesse formato, evite `;` dentro da senha.

## Fontes

- [oxmysql: problemas comuns](https://overextended.dev/oxmysql/issues)

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
