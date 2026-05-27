# home-assistant

Home Assistant deployment for the homelab (gpu1 / Coolify).

- Image: `ghcr.io/home-assistant/home-assistant:stable`
- Networking: `host` (for LAN device auto-discovery — mDNS/SSDP)
- Config persisted in the `ha-config` named volume
- Web UI on port **8123**; routed at https://home.loganmiller.dev via Cloudflare Tunnel
  (tunnel → `http://localhost:8123` directly, bypassing Traefik because of host networking)

Reverse-proxy note: `configuration.yaml` must contain an `http.trusted_proxies` block
(127.0.0.1, ::1) or HA returns `400: Bad Request` behind the tunnel.
