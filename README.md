<div align="center">

<img src="logo.png" alt="Velqur Tools Logo" width="76" height="76" />

# 🧰 Velqur Tools Hub — Zero-Server Browser Utilities

**6 free, zero-signup, 100% client-side web utilities engineered in India by [Velqur](https://velqur.in/) — live at [tools.velqur.in](https://tools.velqur.in/).**

[![Live Hub](https://img.shields.io/badge/Live-tools.velqur.in-059669?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tools.velqur.in/)
[![Privacy](https://img.shields.io/badge/Execution-100%25%20Client--Side-10B981?style=for-the-badge)](https://velqur.in/privacy.html)
[![Utilities](https://img.shields.io/badge/Suite-6%20Free%20Tools-38BDF8?style=for-the-badge)](https://tools.velqur.in/#tools-catalog)
[![HTTPS](https://img.shields.io/badge/SSL-Enforced%20HTTPS-6366F1?style=for-the-badge)](https://tools.velqur.in/)

**[🚀 Launch Tools Hub](https://tools.velqur.in/)** · **[🏢 Velqur Studio HQ](https://velqur.in/)** · **[💬 Haal Chaal App](https://haalchaal.velqur.in/)** · **[🛡️ Privacy Policy](https://velqur.in/privacy.html)**

</div>

---

## ✨ Live Utilities Suite (`100% Client-Side`)

Every tool runs strictly inside your browser tab using native Web APIs — **passwords, JWTs, JSON, UPI IDs, shop logos, financial numbers, and 3D Cube camera frames never leave your device.**

| Utility | Live URL | Key Capabilities |
| :--- | :--- | :--- |
| **📲 UPI & Branded QR Studio** | [`tools.velqur.in/qr-studio`](https://tools.velqur.in/qr-studio) | Official NPCI `upi://pay` QR codes (GPay, PhonePe, Paytm, BHIM), custom shop logo upload, dual-tone gradients, 5 dot shapes, 3 eye styles, Wi-Fi, WhatsApp, vCard 3.0 & Email QRs, live WCAG contrast guard, HD PNG, Vector SVG & Printable Shop Standees. |
| **🔐 Dev & Security Workbench** | [`tools.velqur.in/dev-utils`](https://tools.velqur.in/dev-utils) | **6-in-1:** Web Crypto CSPRNG Password, Passphrase & UUID/API-Key Vault, JSON Formatter/Validator/Key Sorter, Offline JWT Inspector (IST/UTC), UTF-8 Base64 & SHA-256/384/512 Checksum Verifier, Unix Epoch & Live Regex Tester, and Word/9-Case Studio. |
| **💻 Terminal & SSH Center** | [`tools.velqur.in/ssh-tools`](https://tools.velqur.in/ssh-tools) | **250+ verified commands** across **26 categories** (Linux, SSH, Docker, Kubernetes, PM2, Nginx/SSL, Git, systemd, UFW, MySQL, PostgreSQL, MongoDB, Redis) + Live SSH/Rsync/Tunnel Builder, Visual Chmod Calculator, `/` instant search & `.sh` bookmark export. |
| **🤖 AI Prompt Dispenser & Lab** | [`tools.velqur.in/ai-prompts`](https://tools.velqur.in/ai-prompts) | **6 specialized engines** (DaVinci/Midjourney 8K, Fliki/Reels, Canva Pro, ChatGPT/Gemini/Claude, Staff Code Architect, SEO & YouTube) with Prose/Markdown/XML modes, Hinglish/Hindi options, live Quality Score, editable ticket & local favorites. |
| **📈 Crypto Futures & Indian SIP / SWP** | [`tools.velqur.in/crypto-calculator`](https://tools.velqur.in/crypto-calculator) | Live **Binance 24h spot tickers** + USD/INR sync, isolated 1–125x leverage PnL, liquidation, exact breakeven, Stop-Loss Risk:Reward & 30% VDA tax estimate + Indian Monthly SIP, Annual Step-Up SIP, Lumpsum & SWP income with 6% inflation, 12.5% LTCG & `.csv` export. |
| **🧊 3D Rubik's Cube Camera Solver** | [`tools.velqur.in/speedcube`](https://tools.velqur.in/speedcube) | Live **3×3 camera color scanner**, spin-locked Three.js WebGL cube, 6 Face-Snap views, synchronized 2D Net map, non-blocking Kociemba Web Worker solver (~20 moves), plain-English turn coach, live 3D CFOP demos & WCA Ao5 timer. |

---

## 🔄 Auto-Sync Master Registry (`tools-registry.json`)

This repository serves as the **single source of truth** for the Velqur web utilities ecosystem via [`tools-registry.json`](tools-registry.json):

- Adding a new tool entry to `tools-registry.json` automatically synchronizes it across **`velqur.in`** (Studio HQ), **`tools.velqur.in`** (Tools Hub), and the *"More Free Tools"* switcher inside every individual tool page.
- Shared dual-theme persistence (`hc_theme`) keeps Dark & Light preferences unified across all tools.

---

## 📂 Repository Structure

```text
velqur-tools/
├── index.html               # Velqur Tools Hub (live search, mini-widgets & matrix)
├── tools-registry.json      # Master JSON registry (auto-synced across velqur.in)
├── qr-studio.html           # UPI & Branded QR Studio (/qr-studio)
├── dev-utils.html           # 6-in-1 Dev & Security Workbench (/dev-utils)
├── ssh-tools.html           # 250+ Terminal & SSH Command Center (/ssh-tools)
├── ai-prompts.html          # 6-Engine AI Prompt Lab (/ai-prompts)
├── crypto-calculator.html   # Crypto Futures & Indian SIP / SWP Terminal (/crypto-calculator)
├── speedcube.html           # 3D Rubik's Cube Camera Solver (/speedcube)
├── logo.png / icon.png      # Official Velqur & Haal Chaal brand assets
├── sitemap.xml / robots.txt # Search engine crawling & canonical indexing
└── CNAME                    # Custom domain binding (tools.velqur.in)
```

---

## 🛠️ Tech Stack

- **UI & Styling:** Semantic HTML5, Tailwind CSS, Custom Glassmorphic CSS Variables, Vanilla ES6+ JavaScript.
- **Browser APIs:** Web Crypto API (`getRandomValues` + `SubtleCrypto`), Three.js (WebGL), Web Workers, `getUserMedia` Camera API, Canvas 2D & Vector SVG export, `localStorage`.
- **SEO & Discovery:** Extensionless canonical URLs, JSON-LD Structured Data (`WebApplication`, `CollectionPage`, `HowTo`, `FAQPage`, `BreadcrumbList`), Google & Bing Webmaster verification.

---

## 🚀 Local Preview

```bash
git clone https://github.com/Velqur/velqur-tools.git
cd velqur-tools
python3 -m http.server 8000
# Open http://localhost:8000
```

---

<div align="center">

Engineered in India by **[Velqur](https://velqur.in/)** · Founded by **Ankit Shrivastav** · Support: [customerservice@velqur.in](mailto:customerservice@velqur.in)

</div>
