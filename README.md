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
| [Atelier Kaouech](https://atelierkaouech.hedikaouech.com) | Live website for a carpentry workshop | HTML, CSS, JavaScript |

## 📸 My work in pictures

### KT Pro
🌐 [ktprobyalvs.com](https://ktprobyalvs.com/)

Showcase and ordering site for professional workwear, with a cart and ordering over WhatsApp. Built as a team with Django.

<img src="assets/ktpro-1.jpg" width="49%" alt="KT Pro home page"> <img src="assets/ktpro-2.jpg" width="49%" alt="KT Pro collection"> 

### Atelier Kaouech
🌐 [atelierkaouech.hedikaouech.com](https://atelierkaouech.hedikaouech.com) · 💻 [Code](https://github.com/mohamed-hedi-kaouech/Atelier-Kaouech)

Website for a carpentry workshop in Ras Jbel, with a project gallery and quote requests over WhatsApp.

<img src="assets/atelier-1.jpg" width="49%" alt="Atelier home page"> <img src="assets/atelier-2.jpg" width="49%" alt="Atelier gallery"> 

### FinTrust
💻 [Desktop](https://github.com/mohamed-hedi-kaouech/Esprit-PIDEV-3A28-2026-FinTrust) · [Web](https://github.com/mohamed-hedi-kaouech/Esprit-PIDEV-3A28-2526-Symfony-Fintrust)

Digital banking platform built as a team at Esprit: KYC, wallets, loans and budgets. JavaFX and MySQL.

<img src="assets/fintrust-1.jpg" width="49%" alt="FinTrust admin dashboard"> <img src="assets/fintrust-2.jpg" width="49%" alt="FinTrust client dashboard"> 

### STB Operations Platform
💻 [Code](https://github.com/mohamed-hedi-kaouech/STB-Stage-2026)

Internship project at STB Bank: equipment, maintenance, suppliers and work orders, on C# microservices.

<img src="assets/stb-1.jpg" width="49%" alt="STB equipment management"> <img src="assets/stb-2.jpg" width="49%" alt="STB agency map"> 

### Local Budget
💻 [Code](https://github.com/mohamed-hedi-kaouech/LocalBudget)

Privacy-first budget and expense tracker in Flutter. No account, the data stays on the phone.

<img src="assets/localbudget-history.jpg" width="24%" alt="localbudget-history"> <img src="assets/localbudget-insights.jpg" width="24%" alt="localbudget-insights"> <img src="assets/localbudget-add.jpg" width="24%" alt="localbudget-add">

### Lumen Post
Source not published yet

Send a message with flashes of light: the lamp turns text into Morse and blinks the torch, the eye reads it back through the camera. Flutter.

<img src="assets/lumen-lamp.jpg" width="24%" alt="lumen-lamp"> <img src="assets/lumen-eye.jpg" width="24%" alt="lumen-eye">

### Aqua smart farm
💻 [Hardware code](https://github.com/LumosDhia/hackathon-kizuna-aqua/tree/main/hardware)

ESP32 board reading soil, tank, rain and air sensors and driving a water pump. Kizuna Hackathon 2026, team of four.

<img src="assets/aqua-board.jpg" width="60%" alt="Aqua smart farm board">

🌐 This portfolio, self-hosted on my homelab: [hedikaouech.com](https://www.hedikaouech.com)

## 🛠️ Tools

![Skills](https://skillicons.dev/icons?i=php,symfony,java,cs,python,js,html,css,mysql,postgres,docker,linux,debian,nginx,cloudflare,arduino,git&perline=9)

## 💼 Experience

- Software development intern, **STB Bank** (2026)
- Developer, **Smart for Green** (2023)
