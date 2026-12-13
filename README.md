# Hi, I'm Mohamed Hedi Kaouech 👋

4th year engineering student at **Esprit** (2026–2027), learning **cybersecurity and cloud engineering**. Based in Ras Jbel, Bizerte, Tunisia.

🌐 **[www.hedikaouech.com](https://www.hedikaouech.com)**

## 🌱 Smart farm: Aqua

Built in two days at Kizuna Hackathon 2026 (Tunisia × Japan), in a team of four. I did the smart farm part: an ESP32 board that reads soil, tank, rain and air sensors and drives a water pump, plus its firmware, a simulated board and the device API.

[My hardware part](https://github.com/LumosDhia/hackathon-kizuna-aqua/tree/main/hardware) · [Team project](https://github.com/LumosDhia/hackathon-kizuna-aqua)

## 🖥️ My homelab

I run my own Debian server, which hosts my website on my own domain and my private Git.

```mermaid
flowchart TD
    V[Visitors] --> CF[Cloudflare DNS, proxy and Access] --> T[Cloudflare Tunnel] --> N
    D[My devices] --> TS[Tailscale VPN] --> N
    subgraph S[Debian server, encrypted disk]
        N[Nginx reverse proxy]
        N --> P[Portfolio]
        N --> F[Forgejo, private Git]
        N --> NC[Nextcloud]
        N --> A[n8n automation]
    end
```

Services run in Docker, protected by a firewall and Fail2ban, with daily backups.

## 🚀 Projects

| Project | What it is | Tech |
|---|---|---|
| [FinTrust (web)](https://github.com/mohamed-hedi-kaouech/Esprit-PIDEV-3A28-2526-Symfony-Fintrust) | Digital banking platform, team project at Esprit | Symfony, MySQL |
| [FinTrust (desktop)](https://github.com/mohamed-hedi-kaouech/Esprit-PIDEV-3A28-2026-FinTrust) | Desktop side of the same platform | Java, JavaFX |
| [localbudget](https://github.com/mohamed-hedi-kaouech/localbudget) | Privacy-first budget and expense tracker | Flutter |
| [Atelier Kaouech](https://mohamed-hedi-kaouech.github.io/Atelier-Kaouech/) | Live website for a carpentry workshop | HTML, CSS, JavaScript |

## 🛠️ Tools

![Skills](https://skillicons.dev/icons?i=php,symfony,java,cs,python,js,html,css,mysql,postgres,docker,linux,debian,nginx,cloudflare,arduino,git&perline=9)

## 💼 Experience

- Software development intern, **STB Bank** (2026)
- Developer, **Smart for Green** (2023)
