# Nextcloud

## What

Nextcloud is my self-hosted cloud storage and collaboration platform. I use it as a replacement for Google Drive / iCloud — files, calendar, contacts, and photos.

## Where

Runs on **london-b** via Nextcloud AIO (All-in-One) Docker image. AIO bundles Nextcloud, the database, Redis, and a reverse proxy into a single managed stack.

- URL: [cloud.pez.sh](https://cloud.pez.sh)
- Port: 11000 (AIO proxy)
- No Authelia — handled by Nextcloud's own auth

## Storage

Data stored on the ZFS pool `hdd` on london-b. The ZFS RAIDZ1 arrays provide redundancy for the file data.
