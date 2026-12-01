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
- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The standalone **Zero Trust Network Access (ZTNA)** and network tunneling market is estimated at **$1.6B–$2.4B in 2026** (growing at ~24% CAGR toward $11B by 2033, with broader platform-bundled ZTNA/SASE exceeding $47B) as organizations replace legacy VPNs and open firewall ports with identity-aware, outbound-only ingress. The sector is **moderately concentrated at the enterprise top**—where SASE/SSE platform heavyweights (Cloudflare, Zscaler, Palo Alto Networks, Microsoft, Cisco) capture consolidated budgets—while remaining **fragmented across developer, DevOps, and self-hosted segments**, allowing specialized cloud vendors (Tailscale, Teleport, Twingate, ngrok) and open-source tools to flourish.

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Tunnel (cloudflared)](https://developers.cloudflare.com/tunnel/)** | Outbound-only daemon connecting origins to Cloudflare's edge with optional Zero Trust Access policies, Quick Tunnels, and Named Tunnels. | **$7/user/month** (Zero Trust Pay-as-you-go); additional tunnels beyond 1,000 are **$4.50/tunnel/month** | **Free forever**: up to **50 users**, **1,000 tunnels**, 150k DNS queries/seat/mo avg, 2 read-only CASB integrations, 24h log retention (ephemeral Quick Tunnels free) | **~$119B–$120B market cap** (NYSE: NET; **$2.17B** FY25 revenue, **$2.73B+** TTM) |
| **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel/)** | Public-internet ingress for Tailscale's WireGuard mesh VPN exposing local services via `*.ts.net` with node-terminated TLS. | **$8/user/month** (Standard plan for commercial teams; Funnel carries no extra per-feature fee) | **Free forever** (Personal, non-commercial): up to **6 users**, **unlimited devices**, **3 ACL groups**, 50 tagged resources, 1,000 ephemeral mins/mo; Funnel limited to ports **443, 8443, 10000** | **~$1.45B–$1.5B valuation** ($160M Series C, Apr 2025; **~$45M+** est. ARR) |
| **[Teleport](https://goteleport.com/)** | Identity-aware access plane for SSH, Kubernetes, databases, RDP, and web apps using short-lived certificates. | **~$15/resource/month** (Team tier est. $12–$18/TPR/mo; Enterprise Cloud ~$24–$40+/TPR/mo; self-hosted from ~$15k/yr) | **14-day free trial** on Teleport Enterprise Cloud (full managed tenant with baseline audit/session storage); **Community Edition free forever** (self-hosted OSS core without enterprise SSO/compliance) | **$1.1B valuation** ($110M Series C; **~$25M–$100M** est. annual revenue) |
| **[Twingate](https://www.twingate.com/)** | Zero trust access platform with an Identity Firewall delivering least-privilege, just-in-time access without exposing public endpoints. | **$5/user/month** billed annually (Teams plan, up to 50–100 users); Business from **$10/user/month** annual | **Free forever** (Starter plan): up to **5 users** (+1 admin), **5 devices/user**, and **10 remote networks** | **$400M valuation** ($67M raised, Series B; **~$10M–$50M** est. annual revenue) |
| **[ngrok](https://ngrok.com/)** | Developer-first ingress and tunneling platform supporting HTTP/TCP/TLS tunnels, Traffic Policy, and endpoint pooling. | **$10/month** monthly (**$8/month** annual) for Hobbyist ($10 credit); Pay-as-you-go from **$20/month** base (+$0.10/GB egress) | **Free forever**: **1 dev domain** (with browser warning interstitial), **1 GB egress/mo**, **20k HTTP req/mo**, **5k TCP conn/mo** (card required), **3 online endpoints**, 3 agents | **~$200M est. valuation** ($50M Series A; **~$10M–$50M** est. annual revenue) |
| **[Pomerium](https://www.pomerium.com/)** | Identity-aware reverse proxy with per-request OIDC/SAML authorization, context-aware policies, and Kubernetes ingress. | **$7/user/month** billed annually (**$9/user/month** monthly) for Pomerium Zero Business (managed control plane) | **Free forever** (Pomerium Zero Personal): **1 cluster**, **10 routes**, **5 policies**, **1 custom domain** (plus free self-hosted OSS Pomerium Core) | **~$50M est. valuation** ($17.5M–$18M raised, Series A; **~$2.4M** est. ARR) |
| **[Inlets](https://inlets.dev/)** | Cloud-native L4 TCP/HTTP/WebSocket tunnel and reverse proxy for exposing local and private services behind NAT. | **$25/month** (inlets Personal, non-commercial); **$50/month** (inlets Pro Commercial); **$250/month** (inlets Uplink) | **14-day free trial** of inlets Pro via evaluation JWT license key (OSS `inlets` CLI is free forever for HTTP/WebSocket only, no raw L4 TCP) | **Bootstrapped micro-entity** (OpenFaaS Ltd, UK private company; est. **<$5M** ARR) |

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
