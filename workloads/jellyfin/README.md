# Jellyfin

## What

Jellyfin is my open-source media server. It's the free alternative to Plex, and I run both so I can compare them and because some clients work better with one than the other.

## Where

Runs on **london-b** in Docker. Media is served directly from the ZFS pool `hdd`.

- URL: [jellyfin.pez.sh](https://jellyfin.pez.sh)
- Port: 8096
- No Authelia — handled by Jellyfin's own auth

## Storage

Media lives on the ZFS pool `hdd` on london-b. Jellyfin reads from the same library paths as Plex.
