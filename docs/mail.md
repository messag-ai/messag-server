# Mail

messag.ai sends a few mails: invites, password resets, email confirmations and notices when an email changes.

## Without mail (`MESSAG_MAIL_PROVIDER=none`, the default)

Nothing is sent. When you invite someone, the Invites page shows the invite link once: copy it and send it yourself.
People can't reset a forgotten password by mail; an admin resets it for them.

## SMTP (`MESSAG_MAIL_PROVIDER=smtp`)

```sh
MESSAG_MAIL_PROVIDER=smtp
MESSAG_MAIL_FROM=messag@example.com
MESSAG_SMTP_HOST=smtp.example.com
MESSAG_SMTP_PORT=587
MESSAG_SMTP_SECURITY=STARTTLS
MESSAG_SMTP_USERNAME=messag@example.com
MESSAG_SMTP_PASSWORD=<app password>
```

- `STARTTLS` (port 587) and `TLS` (port 465) check the server's certificate and host name. `NONE` sends in the clear:
  only for a relay on a trusted network (for example port 25 on your own mail server).
- Microsoft 365 and Google Workspace accept SMTP with an app password or an SMTP relay; check your provider's guide.
- Mails wait in an outbox and are retried for about an hour (1, 3, 7, 15 and 30 minutes) when the server can't be
  reached. A refused address fails at once. The identity log shows one line per mail (never the address or the link):
  `docker compose logs identity | grep Mail`.
- The mails carry the messag.ai look and the footer "Sent by messag.ai".

Apply a change with `docker compose up -d`.
