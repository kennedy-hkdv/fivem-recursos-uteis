# FiveM: Table doesn't exist (SQL não importado)

🇺🇸 [Read in English](en/tabela-nao-existe-no-banco.md)

**Mensagem no console/tela:**

```
Table 'meubanco.users' doesn't exist
```

## O que significa
O script procura uma tabela que não foi criada no banco configurado.

## Como corrigir
1. Procure um arquivo `.sql` na pasta do script.
2. Faça backup do banco.
3. Importe o arquivo no banco **que está no seu `mysql_connection_string`** (no HeidiSQL: Arquivo > Executar arquivo SQL).
4. Reinicie o servidor.

---

[⬅️ Todos os erros](README.md) · [🏠 Início](../README.md) · Não resolveu? [Abra uma issue](https://github.com/kennedy-hkdv/fivem-recursos-uteis/issues) com a mensagem completa do console.
