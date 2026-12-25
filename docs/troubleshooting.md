# Troubleshooting

Start with `docker compose ps` (every service should be `running` and the three messag.ai ones `healthy`) and
`docker compose logs --tail=100 identity exchange gateway`.

| What you see | What to do |
| --- | --- |
| `docker compose up` stops with "Set MESSAG_... in .env" | Set that variable in `.env`. |
| "invalid reference format ... must be lowercase", "pull access denied" or "not found" for `.../messag-identity` (or exchange, gateway) | `MESSAG_REGISTRY` or `MESSAG_VERSION` in `.env` is mistyped. Remove the `MESSAG_REGISTRY` line (or set it to `ghcr.io/messag-ai`, lower case, no trailing `/`) and use `latest` or a version from [Releases](https://github.com/messag-ai/messag-server/releases). The images are public; `docker login` is not needed. |
| Caddy exits with "wrong argument count ... after 'email'" | The email block at the top of `Caddyfile` is on but `MESSAG_ACME_EMAIL` is empty: set it, or put the `# ` back. |
| A service restarts with "cannot start: missing setting(s) ..." | The named setting is empty or too short (secrets need 32 characters). |
| "CCS_INTERNAL_JWT_SECRET must differ from CCS_JWT_SECRET" | Give `MESSAG_INTERNAL_JWT_SECRET` its own value. |
| Caddy logs certificate errors | DNS of `MESSAG_DOMAIN` must point at this machine and ports 80 and 443 must be reachable from the internet; or see docs/tls-behind-a-proxy.md. |
| No setup code in the log | An account already exists (setup happens once), or set `MESSAG_SETUP_CODE` and restart identity before the first account. |
| "Too many wrong setup codes" | Wait 15 minutes; copy the code exactly (letters and digits, one dash). |
| Invites show a link instead of sending mail | Mail is off (`MESSAG_MAIL_PROVIDER=none`); see docs/mail.md. |
| Mails don't arrive | `docker compose logs identity | grep Mail`: "not sent yet" lines name the error class (connection, authentication); check the SMTP settings. |
| An app says "This messag.ai server doesn't support ... yet" | The server is older than the app: upgrade the server (README, Upgrade). |
| Sign-in works but the live feed never updates | A proxy in front buffers Server-Sent Events; see docs/tls-behind-a-proxy.md. |
| An app says "That agent only accepts end-to-end encrypted messages" or "update messag.ai to the latest version" (HTTP 403 `E2EE_REQUIRED`) | The organisation requires encryption and that app is too old to encrypt: update it (Downloads page, setup command). |
| An app says it must be updated (HTTP 426) | It is older than `MESSAG_CLIENT_MIN_VERSION`: update it, or lower that setting. |
| The portal shows "Set up encryption to see this here" | That person hasn't set up encryption in the portal yet, so their computer keeps briefs and proposals to itself: set it up (Account, Encryption). |
| The portal shows "Content locked: unlock to read" or "Unlock to approve" | Encryption is set up but not unlocked in this browser: unlock it with the encryption passphrase. |
| An approval says it must be signed with the owner key (`OWNER_SIGNATURE_REQUIRED`) | Reload the page, unlock encryption in this browser and try again. |
| The gateway or exchange log shows websocket close code 1009 | A frame was larger than `MESSAG_WS_MAX_FRAME_BYTES` (1 MiB by default). Current apps split their reports; raise the setting only if it keeps happening. |
| identity is unhealthy after an upgrade | The database change failed: `docker compose logs identity | grep -i flyway`. Restore the backup taken before the upgrade and [open an issue](https://github.com/messag-ai/messag-server/issues). |
