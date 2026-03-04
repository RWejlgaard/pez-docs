# Navidrome

## What

Navidrome is a self-hosted music streaming server. It's compatible with the Subsonic API, which means I can use any Subsonic-compatible client (DSub, Symfonium, etc.) on my phone.

## Where

Runs on **london-b** in Docker. Music library is stored on the ZFS pool `hdd`.

- URL: [music.pez.sh](https://music.pez.sh)
- Port: 4533
- No Authelia — handled by Navidrome's own auth

## Storage

Music library lives on the ZFS pool `hdd` on london-b, alongside the rest of the media.
