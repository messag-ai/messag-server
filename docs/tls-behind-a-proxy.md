# TLS behind an existing proxy

By default Caddy (in `compose.yaml`) gets a certificate for `MESSAG_DOMAIN` and is the only service with open ports.

## You already have a reverse proxy or load balancer

Keep Caddy as the entry of this project and let your proxy forward to it, or replace Caddy's site block.

**Option A: your proxy terminates TLS and forwards to Caddy over plain HTTP.** Change the site address in `Caddyfile`
to `http://{$MESSAG_DOMAIN}` so Caddy doesn't ask for a certificate, set `MESSAG_HTTP_PORT` to a free port, and point
your proxy at it. If people reach your proxy at an address other than `https://<MESSAG_DOMAIN>`, set
`MESSAG_PUBLIC_URL` to it (links in mails and the setup command use it). Your proxy must:

- pass the `Host` header unchanged and set `X-Forwarded-Proto: https`;
- allow websockets (`Upgrade`/`Connection` headers) on `/ws/`;
- not buffer responses on `/portal/feed/stream` (Server-Sent Events) and allow long-lived connections (an hour or more);
- accept request bodies up to 1 MB.

Then also trust your proxy in Caddy, so the client address reaches the rate limits, by adding to the global block:

```
servers {
	trusted_proxies static <your proxy's address or range>
}
```

**Option B: an internal certificate authority.** Put your certificate and key in a folder mounted into the Caddy
container and use `tls /certs/cert.pem /certs/key.pem` in the site block.

## Local test without a domain

`MESSAG_DOMAIN=localhost` makes Caddy use its own local certificate authority; browsers warn until you trust it. See
"Try it on your own computer" in README.md.
