<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust Network Tunneling Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling?style=flat-square&logo=github&color=blue" alt="GitHub forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling?style=flat-square&color=green" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling?style=flat-square&color=teal" alt="Last commit" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-Network-Tunneling/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust Network Tunneling — Curated ZTNA, Reverse Proxy & Secure Ingress Guide

**🔐 Curated Directory of Zero Trust Network Access (ZTNA) SaaS Platforms, Self-Hosted Reverse Proxies & Open-Source Tunneling Tools**  
*🚀 Focused on Identity-Aware Tunnels, NAT Traversal, WireGuard Mesh VPNs & Secure Ingress Without Open Ports*  
**🗓️ Last updated: December 2026**

This repository tracks the top **☁️ SaaS platforms** and **🔓 open-source GitHub projects** for **Zero Trust Network Tunneling**. Zero trust tunneling tools expose local, homelab, and private cloud services to the internet without opening inbound firewall ports—replacing legacy IPsec/OpenVPN setups and static port-forwarding with outbound-only encrypted tunnels, OIDC/SAML single sign-on, mutual TLS (mTLS), and least-privilege access policies.

Whether you are searching for a **self-hosted Cloudflare Tunnel alternative**, an **open-source ngrok alternative**, a **WireGuard-based ZTNA mesh**, or an **identity-aware reverse proxy** for Kubernetes and homelab infrastructure, this guide compares pricing, free tier limits, company scale, and GitHub community adoption side by side.

> 💡 **Open-source emphasis**: The open-source directory below is ranked by live GitHub Stars_Counts ⭐ and covers self-hosted tunnel servers (`frp`, `rathole`, `bore`, `sish`), identity-aware proxies (`Pomerium`, `Authelia`, `OAuth2 Proxy`, `Ory Oathkeeper`), and programmable zero trust overlays (`Headscale`, `NetBird`, `OpenZiti`, `Pangolin`, `Octelium`).

🙌 Contributions welcome! Open a pull request to add or update entries.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#%EF%B8%8F-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#%EF%B8%8F-open-source-github-projects)
- [🧭 Selection Guide: Choosing a Zero Trust Tunnel](#-selection-guide-choosing-a-zero-trust-tunnel)
- [❓ Frequently Asked Questions (FAQ)](#-frequently-asked-questions-faq)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#%EF%B8%8F-disclaimer)
- [Star History](#star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

📈 The standalone **Zero Trust Network Access (ZTNA)** and network tunneling market is estimated at **$1.6B–$2.4B in 2026** (growing at ~24% CAGR toward $11B by 2033, with broader platform-bundled ZTNA/SASE exceeding $47B) as organizations replace legacy VPNs and open firewall ports with identity-aware, outbound-only ingress. The sector is **moderately concentrated at the enterprise top**—where SASE/SSE platform heavyweights (Cloudflare, Zscaler, Palo Alto Networks, Microsoft, Cisco) capture consolidated budgets—while remaining **fragmented across developer, DevOps, and self-hosted segments**, allowing specialized cloud vendors (Tailscale, Teleport, Twingate, ngrok) and open-source tools to flourish.

## ☁️ SaaS/Hosted Platforms

| 🏷️ Product | 📝 Description | 💳 Pricing (Starting Paid Tier) | 🆓 Free Tier Limit | 🏢 Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Tunnel (cloudflared)](https://developers.cloudflare.com/tunnel/)** | Outbound-only daemon connecting origins to Cloudflare's edge with optional Zero Trust Access policies, Quick Tunnels, and Named Tunnels. | **$7/user/month** (Zero Trust Pay-as-you-go); additional tunnels beyond 1,000 are **$4.50/tunnel/month** | **Free forever**: up to **50 users**, **1,000 tunnels**, 150k DNS queries/seat/mo avg, 2 read-only CASB integrations, 24h log retention (ephemeral Quick Tunnels free) | **~$119B–$120B market cap** (NYSE: NET; **$2.17B** FY25 revenue, **$2.73B+** TTM) |
| **[Tailscale Funnel](https://tailscale.com/kb/1223/funnel/)** | Public-internet ingress for Tailscale's WireGuard mesh VPN exposing local services via `*.ts.net` with node-terminated TLS. | **$8/user/month** (Standard plan for commercial teams; Funnel carries no extra per-feature fee) | **Free forever** (Personal, non-commercial): up to **6 users**, **unlimited devices**, **3 ACL groups**, 50 tagged resources, 1,000 ephemeral mins/mo; Funnel limited to ports **443, 8443, 10000** | **~$1.45B–$1.5B valuation** ($160M Series C, Apr 2025; **~$45M+** est. ARR) |
| **[Teleport](https://goteleport.com/)** | Identity-aware access plane for SSH, Kubernetes, databases, RDP, and web apps using short-lived certificates. | **~$15/resource/month** (Team tier est. $12–$18/TPR/mo; Enterprise Cloud ~$24–$40+/TPR/mo; self-hosted from ~$15k/yr) | **14-day free trial** on Teleport Enterprise Cloud (full managed tenant with baseline audit/session storage); **Community Edition free forever** (self-hosted OSS core without enterprise SSO/compliance) | **$1.1B valuation** ($110M Series C; **~$25M–$100M** est. annual revenue) |
| **[Twingate](https://www.twingate.com/)** | Zero trust access platform with an Identity Firewall delivering least-privilege, just-in-time access without exposing public endpoints. | **$5/user/month** billed annually (Teams plan, up to 50–100 users); Business from **$10/user/month** annual | **Free forever** (Starter plan): up to **5 users** (+1 admin), **5 devices/user**, and **10 remote networks** | **$400M valuation** ($67M raised, Series B; **~$10M–$50M** est. annual revenue) |
| **[ngrok](https://ngrok.com/)** | Developer-first ingress and tunneling platform supporting HTTP/TCP/TLS tunnels, Traffic Policy, and endpoint pooling. | **$10/month** monthly (**$8/month** annual) for Hobbyist ($10 credit); Pay-as-you-go from **$20/month** base (+$0.10/GB egress) | **Free forever**: **1 dev domain** (with browser warning interstitial), **1 GB egress/mo**, **20k HTTP req/mo**, **5k TCP conn/mo** (card required), **3 online endpoints**, 3 agents | **~$200M est. valuation** ($50M Series A; **~$10M–$50M** est. annual revenue) |
| **[Pomerium](https://www.pomerium.com/)** | Identity-aware reverse proxy with per-request OIDC/SAML authorization, context-aware policies, and Kubernetes ingress. | **$7/user/month** billed annually (**$9/user/month** monthly) for Pomerium Zero Business (managed control plane) | **Free forever** (Pomerium Zero Personal): **1 cluster**, **10 routes**, **5 policies**, **1 custom domain** (plus free self-hosted OSS Pomerium Core) | **~$50M est. valuation** ($17.5M–$18M raised, Series A; **~$2.4M** est. ARR) |
| **[Inlets](https://inlets.dev/)** | Cloud-native L4 TCP/HTTP/WebSocket tunnel and reverse proxy for exposing local and private services behind NAT. | **$25/month** (inlets Personal, non-commercial); **$50/month** (inlets Pro Commercial); **$250/month** (inlets Uplink) | **14-day free trial** of inlets Pro via evaluation JWT license key (OSS `inlets` CLI is free forever for HTTP/WebSocket only, no raw L4 TCP) | **Bootstrapped micro-entity** (OpenFaaS Ltd, UK private company; est. **<$5M** ARR) |

## 🛠️ Open-Source GitHub Projects

⭐ Sorted by GitHub Stars_Count (descending). Each Stars_Badge links directly to the repository's stargazers page.

- **[frp (fast reverse proxy)](https://github.com/fatedier/frp)** [![GitHub_Stars](https://img.shields.io/github/stars/fatedier/frp?style=social&color=white)](https://github.com/fatedier/frp/stargazers)  
  Widely deployed reverse proxy for exposing local servers behind NAT or firewalls; supports TCP, UDP, HTTP, HTTPS, and STCP via INI/YAML/JSON configs across homelab and enterprise environments.

- **[Caddy](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Extensible, memory-safe reverse proxy and web server in Go with automatic Let's Encrypt HTTPS, mTLS termination, and plugin support for forward-auth zero trust pipelines.

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native application proxy and edge router featuring dynamic service discovery, automatic TLS, and ForwardAuth middleware for identity-aware ingress.

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Open-source, self-hosted implementation of the Tailscale control server; enables WireGuard mesh networking with ACLs without relying on Tailscale's hosted coordination plane.

- **[Tailscale (Client)](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Open-source WireGuard-based mesh VPN client supporting NAT traversal, MagicDNS, ACLs, and identity-provider SSO integration.

- **[nps](https://github.com/ehang-io/nps)** [![GitHub_Stars](https://img.shields.io/github/stars/ehang-io/nps?style=social&color=white)](https://github.com/ehang-io/nps/stargazers)  
  Lightweight, high-performance intranet penetration and NAT traversal proxy server supporting TCP, UDP, SOCKS5, HTTP, and P2P tunnels with a full web management dashboard.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source, self-hostable Zero Trust networking platform powered by peer-to-peer WireGuard, SSO/OIDC authentication, posture checks, and granular network access policies.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  OpenID Certified SSO and Multi-Factor Authentication portal designed to sit behind reverse proxies and tunnel endpoints to enforce zero trust application access.

- **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub_Stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Self-hosted identity-based remote access platform with a tunneled reverse proxy and WireGuard-based P2P VPN; provides browser-based app access, zero-trust policies, automatic SSL, and a dashboard UI.

- **[localtunnel](https://github.com/localtunnel/localtunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/localtunnel/localtunnel?style=social&color=white)](https://github.com/localtunnel/localtunnel/stargazers)  
  Simple Node.js-based tunnel that assigns a public URL (e.g., `https://xyz.localtunnel.me`) to a local port for quick testing and webhook development.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source zero trust infrastructure access plane replacing static keys and VPNs with short-lived certificates for SSH, Kubernetes, databases, and internal web apps.

- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable overlay networking tool built at Slack using mutual cryptographic identity certificates, Noise protocol encryption, and security-group firewall rules.

- **[GOST (GO Simple Tunnel)](https://github.com/ginuerzh/gost)** [![GitHub_Stars](https://img.shields.io/github/stars/ginuerzh/gost?style=social&color=white)](https://github.com/ginuerzh/gost/stargazers)  
  Multi-protocol encrypted tunnel and proxy chain written in Go, supporting TLS, WebSocket, QUIC, SSH, and port forwarding for secure traffic routing.

- **[ZeroTier](https://github.com/zerotier/ZeroTierOne)** [![GitHub_Stars](https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white)](https://github.com/zerotier/ZeroTierOne/stargazers)  
  Encrypted peer-to-peer virtual networking and software-defined Ethernet switch with NAT traversal and zero-trust flow rules.

- **[cloudflared](https://github.com/cloudflare/cloudflared)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white)](https://github.com/cloudflare/cloudflared/stargazers)  
  Official open-source Cloudflare Tunnel daemon establishing outbound-only encrypted connections from origin servers to Cloudflare's global edge.

- **[Chisel](https://github.com/jpillora/chisel)** [![GitHub_Stars](https://img.shields.io/github/stars/jpillora/chisel?style=social&color=white)](https://github.com/jpillora/chisel/stargazers)  
  Fast TCP/UDP tunnel transported over HTTP and secured via SSH, ideal for traversing restrictive corporate or cloud firewalls as a single Go binary.

- **[OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers)  
  Reverse proxy and middleware providing OIDC, Google, GitHub, and Entra ID authentication in front of internal web applications and tunnel exits.

- **[rathole](https://github.com/rathole-org/rathole)** [![GitHub_Stars](https://img.shields.io/github/stars/rathole-org/rathole?style=social&color=white)](https://github.com/rathole-org/rathole/stargazers)  
  Lightweight, high-performance reverse proxy for NAT traversal written in Rust; supports TCP/UDP forwarding, Noise/TLS encryption, and token-based authentication.

- **[sshuttle](https://github.com/sshuttle/sshuttle)** [![GitHub_Stars](https://img.shields.io/github/stars/sshuttle/sshuttle?style=social&color=white)](https://github.com/sshuttle/sshuttle/stargazers)  
  Transparent proxy server functioning as an over-SSH VPN without requiring remote admin privileges, supporting TCP and DNS tunneling.

- **[bore](https://github.com/ekzhang/bore)** [![GitHub_Stars](https://img.shields.io/github/stars/ekzhang/bore?style=social&color=white)](https://github.com/ekzhang/bore/stargazers)  
  Minimalist TCP tunnel in Rust (~400 lines) that exposes local ports through a self-hosted remote server; unopinionated and distributed via Homebrew, AUR, and Docker.

- **[tunnelto](https://github.com/agrinman/tunnelto)** [![GitHub_Stars](https://img.shields.io/github/stars/agrinman/tunnelto?style=social&color=white)](https://github.com/agrinman/tunnelto/stargazers)  
  Rust-based tool and self-hostable server for exposing local web servers to the public internet over WebSocket tunnels.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity- and context-aware access proxy enforcing per-request authorization against OIDC/SAML providers in front of internal apps and APIs.

- **[sish](https://github.com/antoniomika/sish)** [![GitHub_Stars](https://img.shields.io/github/stars/antoniomika/sish?style=social&color=white)](https://github.com/antoniomika/sish/stargazers)  
  Open-source serveo/ngrok alternative providing HTTP(S), WS(S), and TCP tunnels to localhost using only SSH remote port forwarding and a web dashboard.

- **[WireGuard (wireguard-go)](https://github.com/WireGuard/wireguard-go)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-go?style=social&color=white)](https://github.com/WireGuard/wireguard-go/stargazers)  
  Go userspace implementation of the WireGuard cryptographic tunnel protocol that serves as the transport foundation for Tailscale, NetBird, Pangolin, and DefGuard.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Programmable zero-trust overlay network and embedded SDKs enabling dark services with zero open listening ports on the public internet.

- **[Octelium](https://github.com/octelium/octelium)** [![GitHub_Stars](https://img.shields.io/github/stars/octelium/octelium?style=social&color=white)](https://github.com/octelium/octelium/stargazers)  
  FOSS self-hosted unified zero trust secure access platform functioning as a ZTNA control plane, API/AI/MCP gateway, and ngrok alternative.

- **[Ory Oathkeeper](https://github.com/ory/oathkeeper)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/oathkeeper?style=social&color=white)](https://github.com/ory/oathkeeper/stargazers)  
  Cloud-native BeyondCorp-inspired Identity & Access Proxy (IAP) that authenticates, authorizes, and mutates incoming HTTP(S) requests.

- **[DefGuard](https://github.com/DefGuard/defguard)** [![GitHub_Stars](https://img.shields.io/github/stars/DefGuard/defguard?style=social&color=white)](https://github.com/DefGuard/defguard/stargazers)  
  Self-hosted Zero-Trust VPN and access management platform built in Rust adding native WireGuard 2FA/MFA, OIDC SSO, and hardware key support.

- **[inlets-pro](https://github.com/inlets/inlets-pro)** [![GitHub_Stars](https://img.shields.io/github/stars/inlets/inlets-pro?style=social&color=white)](https://github.com/inlets/inlets-pro/stargazers)  
  Cloud-native L4 TCP and HTTP tunnel client/server bridging private clusters and local services to public exit nodes over WebSockets.

- **[Gatecrash](https://github.com/jclement/gatecrash)** [![GitHub_Stars](https://img.shields.io/github/stars/jclement/gatecrash?style=social&color=white)](https://github.com/jclement/gatecrash/stargazers)  
  Self-hosted tunnel server using SSH as the transport layer with automatic Let's Encrypt TLS, passkey/OIDC admin auth, HTTP/TCP tunnels, and two compact binaries.

🧩 **Frameworks for building custom systems**: Combine **Pangolin** or **Octelium** for identity-aware web app exposure, **Gatecrash** for SSH-based tunnels with automatic TLS, and **bore** or **rathole** for lightweight TCP forwarding. Use **Headscale**, **NetBird**, or **DefGuard** for self-hosted WireGuard mesh coordination. For production web ingress, pair **frp**, **sish**, **Caddy**, or **Traefik** with an identity-aware proxy like **Pomerium**, **Authelia**, **OAuth2 Proxy**, or **Ory Oathkeeper**.

## 🧭 Selection Guide: Choosing a Zero Trust Tunnel

| 🎯 Use Case / Search Intent | 🛠️ Recommended Open-Source Tools | ☁️ Recommended SaaS Platforms |
| :--- | :--- | :--- |
| **🌐 Self-Hosted Cloudflare Tunnel Alternative** | Pangolin, frp, Gatecrash, Octelium | Cloudflare Tunnel (`cloudflared`) |
| **⚡ Open-Source ngrok Alternative** | bore, rathole, sish, tunnelto, localtunnel | ngrok, Inlets |
| **🕸️ WireGuard Zero Trust Mesh / VPN Replacement** | Headscale, NetBird, DefGuard, Nebula, ZeroTier | Tailscale Funnel, Twingate |
| **🔐 Identity-Aware Reverse Proxy (OIDC / MFA / mTLS)** | Pomerium, Authelia, OAuth2 Proxy, Ory Oathkeeper | Pomerium Zero, Teleport |
| **🔌 NAT Traversal & Firewall Bypass (TCP/UDP/SSH)** | frp, nps, Chisel, GOST, sshuttle, inlets-pro | Inlets, ngrok |

## ❓ Frequently Asked Questions (FAQ)

### 🛡️ What is Zero Trust Network Tunneling?
Zero trust network tunneling establishes **outbound-only encrypted connections** from private servers, containers, or homelab nodes to an edge relay or reverse proxy. Unlike traditional port forwarding or perimeter VPNs, inbound firewall ports remain closed and every request or session is authenticated and authorized per identity, device posture, and application route.

### 🔄 What are the best open-source alternatives to Cloudflare Tunnel and ngrok?
For full web app ingress with zero-trust auth and dashboards, **Pangolin**, **Octelium**, and **Gatecrash** provide self-hosted Cloudflare Tunnel-like workflows. For lightweight developer HTTP/TCP port exposure (similar to ngrok), **frp**, **rathole**, **sish**, **bore**, and **tunnelto** are the leading self-hostable options.

### 🔑 How do I add SSO/MFA authentication to a self-hosted tunnel?
Pair a transport tunnel (`frp`, `rathole`, `sish`, `Caddy`, or `Traefik`) with an identity-aware access proxy such as **Pomerium**, **Authelia**, **OAuth2 Proxy**, or **Ory Oathkeeper** to enforce OIDC, SAML, passkeys, or hardware-key MFA before traffic reaches internal services.

## 🤝 How to Contribute

1. 🍴 Fork the repo.
2. ✏️ Add/edit entries in `README.md` (follow existing format).
3. 🔗 Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. 🚀 Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⚠️ Disclaimer

- 📚 This is a **community-curated** list — not exhaustive and not an endorsement.
- 🔒 Zero trust tunneling tools expose services to the internet; always pair tunnels with authentication/authorization layers (Access policies, OIDC, mTLS) and review what you expose.
- 💳 Free tiers have limits (request counts, ephemeral URLs, port restrictions) that may not suit production workloads; verify current terms on official pricing pages.
- 🖥️ Self-hosted tunnel servers require a publicly reachable VPS, DNS configuration, and TLS certificate management; secure the admin interfaces appropriately.
- 🚦 Tailscale Funnel has fixed port constraints (443, 8443, 10000) and bandwidth limits; it is not a replacement for a full identity-aware proxy for sensitive applications.

##  Star History

<!-- [![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Zero-Trust-Network-Tunneling&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Zero-Trust-Network-Tunneling&type=date&legend=top-left) -->
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Network-Tunneling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Network-Tunneling&type=date&legend=top-left)

## 💖 Support

🙏 Thank you for checking out **Awesome Zero Trust Network Tunneling**! Keeping curated resources up to date with accurate pricing, free-tier benchmarks, and active open-source projects takes ongoing research and community effort.

If this repository helped you or your team:
- ⭐ **Star** the repo so others can discover it
- 🍴 **Fork** it and submit PRs with new tools or updates
- 📣 **Share** it with fellow homelab operators, developers, and security engineers
- ☕ **Buy me a coffee / Sponsor** my open-source curations via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**

<p align="left">
  <a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee%20%E2%98%95-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" /></a>
</p>

---

**🛠️ Made for homelab operators, developers, platform engineers, and security teams building zero trust ingress without per-seat SaaS lock-in.**  
✨ Let's make network tunneling more open, self-hostable, and identity-aware.
