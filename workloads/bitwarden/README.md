# Bitwarden

## What

Self-hosted Bitwarden (Vaultwarden) for password management. Running my own instance means my vault never leaves infrastructure I control.

## Where

Runs on **helsinki-a** as a Docker container.

- URL: [bitwarden.pez.sh](https://bitwarden.pez.sh)
- Backend port: 8443
- No Authelia — access is controlled by Bitwarden's own auth

## Notes

Bitwarden is on helsinki-a rather than london-b because it needs to be highly available. helsinki-a is the public-facing server and has better uptime characteristics than the physical london servers.
