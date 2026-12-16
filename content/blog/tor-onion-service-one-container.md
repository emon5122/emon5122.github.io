---
title: 'Put any web app on Tor with one container'
date: '2026-12-16'
video: 'QxtvDOimOIQ'
summary: 'OnionForge publishes an existing HTTP service as a persistent Tor onion address from a small YAML file, without changing the app or its Dockerfile.'
---

Publishing a web app as a Tor onion service usually means installing Tor next to the app, editing its image, and looking after key material by hand. I wanted to skip all of that, so I built OnionForge: one container that sits beside the apps you already run and publishes them on Tor.

## The idea

Your application does not need to know Tor exists. It keeps listening on its normal port inside the Docker network. OnionForge runs Tor and Caddy in a single container, and each onion hostname is routed to a service you name in a config file.

```yaml
services:
  backend:
    prefix: myapp
    target: http://backend:8000
```

The `prefix` is optional. When it is set, OnionForge searches once for an onion address that starts with it. Without it you get a random v3 address.

## Add one container

In your compose file, add the OnionForge image next to the app and mount a volume for its state.

```yaml
services:
  backend:
    image: my-backend
    expose:
      - "8000"

  onionforge:
    image: emon5122/onionforge:latest
    restart: unless-stopped
    volumes:
      - onionforge-data:/var/lib/tor
      - ./onionforge.yml:/etc/onionforge/onionforge.yml:ro

volumes:
  onionforge-data:
```

Then run `docker compose up -d` and read `docker compose logs onionforge`. The logs print your address. Open it in Tor Browser; the first visit can take a minute or two while Tor publishes the service descriptor.

## What happens inside

Tor publishes each address, and Caddy routes by hostname to the service behind it. Because the address is derived from the key, OnionForge stores one identity per service in the mounted volume and reuses it on every restart and upgrade. That is why the volume matters: keep it, and the address stays the same.

## What I learned

- Keeping Tor and the reverse proxy in one container, away from the app, makes the app side almost boring: a name and a target.
- The identity is the thing to protect. Treat the volume like a secret and back it up.
- Choosing a long vanity prefix is a time trade-off, since each extra character multiplies the search by 32. Short prefixes are practically instant.

OnionForge is open source under the MIT licence: [github.com/emon5122/onionforge](https://github.com/emon5122/onionforge). The 45-second Short: [youtube.com/shorts/NmqjYAyTaGE](https://youtube.com/shorts/NmqjYAyTaGE).
