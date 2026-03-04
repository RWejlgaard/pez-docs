# Hetzner Cloud

In contrast to the rest of the homelab which is entirely on-prem, I run two cloud servers on Hetzner for services that need a clean, reliable public IP — particularly the mail server (which really doesn't work well from residential addresses) and the traffic gateway.

Hetzner is my cloud provider of choice. Good prices, solid reliability, and datacenters in Germany and Finland.

Both servers are connected to the rest of the homelab via Tailscale, same as everything else.

## Servers

### helsinki-a

The main traffic gateway. All inbound HTTP traffic hits this server first and gets proxied where it needs to go via Caddy. Also runs the auth stack — Authelia, LLDAP, and Bitwarden.

Having the gateway on a cloud server with a clean IP keeps my home IP off DNS records and gives me flexibility to route traffic regardless of what's happening on-prem.

**Running services:**
- Caddy (reverse proxy)
- Authelia (SSO / authentication middleware)
- LLDAP (lightweight LDAP, used by Authelia as the user directory)
- Bitwarden (self-hosted password manager)

### nuremberg-a

Dedicated mail server. Running [poste.io](https://poste.io) in Docker, which bundles Postfix, Dovecot, and a web admin interface into a single container. Having mail on a Hetzner server with a proper PTR record and no residential IP baggage makes deliverability significantly easier.

**Running services:**
- poste.io (full mail stack: SMTP, IMAP, webmail, spam filtering)
