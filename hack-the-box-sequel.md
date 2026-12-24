# Hack The Box — Sequel

**Platform:** Hack The Box, Starting Point
**Service:** MySQL / MariaDB, port 3306
**Status:** Completed, 100%

## Enumeration

The scan showed one main service: **3306/tcp, MySQL/MariaDB**, a database server.

First question before looking for exploits: can I log in without a password? In MySQL the administrator account is called **root**, and on this machine it had no password set.

## Access

```bash
mysql -h <target-ip> -u root --skip-ssl
```

- `mysql` is the client tool. The tool carries the name of the service, like `redis-cli` for Redis or `smbclient` for SMB.
- `-h` is the target host.
- `-u root` is the user.
- `--skip-ssl` was needed because the client demanded an encrypted connection and the old server does not support it. The error was *"SSL is required, but the server does not support it"*. It was not a password problem, it was an encryption problem.

## Inside the database

Every SQL statement ends with `;`. Without it, the prompt changes to `->` and waits forever. Cancel with `\c`.

```sql
SHOW DATABASES;
```

Four databases appear. `information_schema`, `mysql` and `performance_schema` ship with every MySQL/MariaDB installation. The fourth one, **`htb`**, belongs to this machine, so that is the one to inspect.

```sql
USE htb;
SHOW TABLES;
```

Two tables: `config` and `users`.

```sql
DESCRIBE config;
SELECT * FROM config;
SELECT * FROM users;
```

`DESCRIBE` shows the structure of a table, its columns. `SELECT *` shows the stored rows. The flag was in one of those rows.

## Lessons learned

- Port **3306** means MySQL/MariaDB, and the client is `mysql`.
- Always test the open door first: a service that answers without a password needs no exploit.
- Searchsploit results that are only **local** or **DoS** do not give initial access.
- An SSL error on connection is fixed with `--skip-ssl`.
- In SQL, `;` is the Enter key.
- Default databases are noise. Look for the one that does not ship by default.
