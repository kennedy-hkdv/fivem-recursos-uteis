# FiveM: oxmysql unable to establish a connection to the database

🇧🇷 [Ler em português](../oxmysql-unable-to-establish-connection.md)

**Console / screen message:**

```
Unable to establish a connection to the database
```

## Common causes
- Wrong user, password, host or database name.
- MySQL/MariaDB is not running.
- Password with reserved characters (`; , / ? : @ & = + $ #`).

## How to fix
In `server.cfg`, **before** `ensure oxmysql`:

```cfg
set mysql_connection_string "mysql://user:password@localhost/mydb?charset=utf8mb4"
```

If the password has reserved characters, use the semicolon format:

```cfg
set mysql_connection_string "host=localhost;user=user;password=password;database=mydb"
```

In this format, avoid `;` inside the password.

## Sources

- [oxmysql: common issues](https://overextended.dev/oxmysql/issues)

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
