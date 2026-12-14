# FiveM: Table doesn't exist (SQL not imported)

🇧🇷 [Ler em português](../tabela-nao-existe-no-banco.md)

**Console / screen message:**

```
Table 'mydb.users' doesn't exist
```

## What it means
The script is looking for a table that was never created in the configured database.

## How to fix
1. Look for a `.sql` file in the script folder.
2. Back up the database.
3. Import the file into the database **named in your `mysql_connection_string`** (HeidiSQL: File > Run SQL file).
4. Restart the server.

---

[⬅️ All errors](README.md) · [🏠 Home](../../README.md) · Still stuck? [Open an issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) with the full console message.
