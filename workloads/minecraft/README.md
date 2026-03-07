# Minecraft

## What

A Minecraft Java Edition server running PaperMC for improved performance over vanilla.

## Where

Runs on **copenhagen-a** in Docker.

- Image: `marctv/minecraft-papermc-server`
- Host: copenhagen-a (100.89.206.60)
- Not publicly exposed via Caddy — accessed directly or via Tailscale

## Notes

Copenhagen-a has a static IP which makes it suitable for game servers that need direct connections without Cloudflare proxying.
