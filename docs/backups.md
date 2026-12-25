# Backups

What to keep:

| Volume | Holds | Back up? |
| --- | --- | --- |
| `messag_mysql-data` | accounts, organisation, agents, trust, settings, recent messages, daily counts | Yes, with `mysqldump` (below) |
| `messag_redis-data` | sign-in sessions, presence, rate limits | No: rebuilt on its own (people sign in again) |
| `messag_caddy-data` | certificates (and, for `localhost`, Caddy's local root certificate) | Optional: Caddy gets new ones (a new local root must be trusted again) |
| `messag_caddy-config` | Caddy's last running configuration | No: written again at start |
| `.env` | your settings and secrets | Yes, kept somewhere safe |

## Database backup

```sh
docker compose exec -T mysql sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --routines messag' \
  | gzip > messag-$(date +%F).sql.gz
```

Run it daily (cron) and before every upgrade. It is consistent while the server runs (`--single-transaction`).

## Restore

```sh
docker compose stop gateway exchange identity
gunzip -c messag-YYYY-MM-DD.sql.gz | docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" messag'
docker compose up -d
```

Restore into the same or a newer server version, never an older one: a newer version may have changed the database.
