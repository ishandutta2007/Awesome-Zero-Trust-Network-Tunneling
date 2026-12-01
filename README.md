# Awesome-Zero-Trust-Network-Tunneling

## Top Zero Trust Network Tunneling Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity-Aware Tunnels, Reverse Proxies & Secure Ingress*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Network Tunneling**. These tools expose local services to the internet without opening inbound firewall ports, replacing traditional VPNs and port-forwarding with outbound-only connections, identity-based access policies, and encrypted tunnels.

**Examples** include Cloudflare Tunnel, ngrok, Tailscale Funnel, Teleport, Twingate, Pomerium, bore, localtunnel, Pangolin, Inlets, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted tunnel servers, transparent reverse proxy pipelines, and privacy-respecting ingress—ideal for homelab operators, developers, and security teams who want zero trust connectivity without per-endpoint SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Tunnel (cloudflared)](https://developers.cloudflare.com/tunnel/)**  
  Outbound-only daemon that connects origins to Cloudflare's edge, publishing services on custom hostnames with optional Access policies; Quick Tunnels are ephemeral and free, while Named Tunnels provide stable hostnames; accounts include 1,000 tunnels at no cost, with additional capacity at $4.50/tunnel/month [citation:2][citation:9].

- **[ngrok](https://ngrok.com/)**  
  Popular tunneling platform with a free tier (1 dev domain, 20k requests/month) and pay-as-you-go plans ($20/month base with usage credit); supports HTTP/TCP/TLS tunnels, custom domains, Traffic Policy (TPU-based), and endpoint pooling [citation:3][citation:10].

- **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel/)**  
  Public-internet egress for Tailscale's mesh VPN, exposing a local service via `https://<machine>.<tailnet>.ts.net`; free across all plans, requires Tailscale 1.38.3+, and only supports ports 443, 8443, and 10000; TLS terminates on your node, not the relay [citation:4][citation:11].

- **[Teleport](https://goteleport.com/)**  
  Identity-aware access plane for infrastructure (SSH, Kubernetes, databases, RDP, web apps) using short-lived certificates; Community edition is open source, with enterprise features (OIDC/SAML, device trust) in commercial tiers.

- **[Twingate](https://www.twingate.com/)**  
  Zero trust access platform with an Identity Firewall extending granular, just-in-time permissions to users, services, and AI agents; no public endpoints exposed.

- **[Pomerium](https://www.pomerium.com/)**  
  Identity-aware reverse proxy (open-source core) with per-request authorization against OIDC/SAML providers; supports context-aware policies and Kubernetes ingress.

- **[Inlets](https://inlets.dev/)**  
  Tunnel and reverse proxy for exposing local services, with a commercial Pro edition and an open-source core; supports WebSocket, TCP, and HTTP tunnels.

## Open-Source GitHub Projects

- **[Pangolin](https://github.com/fosrl/pangolin)**  
  Self-hosted identity-based remote access platform with tunneled reverse proxy and WireGuard-based P2P VPN; provides browser-based app access with zero-trust policies, automatic SSL, and a dashboard UI; dual-licensed AGPL-3.0 and Fossorial Commercial License [citation:5][citation:12].

- **[bore](https://github.com/ekzhang/bore)**  
  Minimalist TCP tunnel in Rust (~400 lines) that exposes local ports through a remote server; simple to self-host, unopinionated, and distributed via Homebrew, AUR, Docker, and prebuilt binaries; no built-in TLS or auth—bring your own [citation:7].

- **[Gatecrash](https://github.com/jclement/gatecrash)**  
  Self-hosted tunnel server positioning itself as an open alternative to Cloudflare Tunnel and ngrok; uses SSH as the transport layer, with automatic Let's Encrypt TLS, passkey/OIDC admin auth, HTTP and TCP tunnels, and an admin panel; ships as two binaries (~15 MB server, ~7 MB client) [citation:6][citation:13].

- **[localtunnel](https://github.com/localtunnel/localtunnel)**  
  Simple Node.js-based tunnel that assigns a public URL (e.g., `https://xyz.localtunnel.me`) to a local port; lightweight and easy to run, though the public server is best-effort and not suited for production.

- **[Headscale](https://github.com/juanfont/headscale)**  
  Open-source, self-hosted implementation of the Tailscale control server; enables WireGuard mesh networking with ACLs without relying on Tailscale's hosted coordination plane (note: Funnel itself is a Tailscale service feature, not replicated by Headscale).

- **[rathole](https://github.com/rathole-org/rathole)**  
  Lightweight, high-performance reverse proxy for NAT traversal written in Rust; supports TCP/UDP forwarding, TLS encryption, and token-based authentication; a more feature-rich alternative to bore for self-hosted tunneling.

- **[frp (fast reverse proxy)](https://github.com/fatedier/frp)**  
  Widely deployed reverse proxy for exposing local servers behind NAT or firewalls; supports TCP, UDP, HTTP, HTTPS, and STCP; configuration via INI/YAML/JSON, with a long track record of production use in homelab and enterprise contexts.

### Additional Strong Open-Source Options

- **Chisel** — TCP/UDP tunnel over HTTP, using SSH transport; useful for traversing restrictive firewalls.
- **sish** — Open-source serveo/ngrok alternative providing HTTP(S)/TCP tunnels with SSH remote port forwarding, including a web dashboard.
- **tunnelto** — Expose local ports via a public URL, with a self-hostable server written in Rust.
- **WireGuard** — The underlying transport primitive used by Tailscale, Pangolin, and others; not a tunnel manager itself but often the base layer for custom zero trust stacks.

**Frameworks for building custom systems**: Combine **Pangolin** for identity-aware web app exposure with P2P fallback, **Gatecrash** for SSH-based tunnels with automatic TLS, and **bore** or **rathole** for lightweight TCP forwarding. Use **Headscale** if you need self-hosted WireGuard mesh coordination. For production web ingress, pair **frp** or **sish** with an identity-aware proxy like **Pomerium** or **Authelia**.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Zero trust tunneling tools expose services to the internet; always pair tunnels with authentication/authorization layers (Access policies, OIDC, mTLS) and review what you expose.
- Free tiers have limits (request counts, ephemeral URLs, port restrictions) that may not suit production workloads; verify current terms on official pricing pages.
- Self-hosted tunnel servers require a publicly reachable VPS, DNS configuration, and TLS certificate management; secure the admin interfaces appropriately.
- Tailscale Funnel remains in beta and has fixed port constraints and bandwidth limits; it is not a replacement for a full identity-aware proxy for sensitive applications [citation:11].

---

**Made for homelab operators, developers, platform engineers, and security teams building zero trust ingress without per-seat SaaS lock-in.**  
Let's make network tunneling more open, self-hostable, and identity-aware.
