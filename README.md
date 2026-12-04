<div align="center">

# Torion VPN

**The Free, Anonymous, Verifiably No-Log Tor VPN for Windows & Linux.**  
*Every App. Zero Accounts. Zero Leaks.*

[![Website](https://img.shields.io/badge/Website-torionvpn.com-7D4698?style=for-the-badge&logo=torproject&logoColor=white)](https://torionvpn.com/)
[![Version](https://img.shields.io/badge/Release-v1.0.0-success?style=for-the-badge)](https://torionvpn.com/)
[![Tor Engine](https://img.shields.io/badge/Tor-0.4.9-7D4698?style=for-the-badge&logo=torproject&logoColor=white)](https://torionvpn.com/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0078D6?style=for-the-badge)](https://torionvpn.com/)
[![No Logs](https://img.shields.io/badge/Accounts%20%26%20Logs-Zero-brightgreen?style=for-the-badge)](https://torionvpn.com/)

🌐 **[English Website](https://torionvpn.com/)** · 🇮🇹 **[Sito Italiano](https://torionvpn.com/it/)** · 🛡️ **[Live Leak Test](https://torionvpn.com/)** · ⚙️ **[Open Source Engine (C11)](https://github.com/mzguardit/aurelia)**

</div>

---

## Overview

**Torion VPN** is a free, anonymous, strictly no-log Tor VPN for **Windows 10/11** and **Linux (64-bit)** with zero signup required.

Unlike commercial VPNs that route your traffic through a single company-owned datacenter, Torion routes **every application on your PC** through **three independent volunteer-run Tor relays** (`Guard → Middle → Exit`)—never a single company server—enforced by a fail-closed firewall kill switch and full leak protection.

<div align="center">
  <img src="https://torionvpn.com/assets/preview-dark.png" alt="Torion VPN App Preview" width="820" />
</div>

### Website & Live Leak Test Screenshot

> **Nota per l'upload:** *Trascina qui sotto lo screenshot di `https://torionvpn.com/` direttamente nell'editor di GitHub (e poi elimina questa riga).*

<!-- TRASCINA QUI LO SCREENSHOT DEL SITO torionvpn.com -->

---

## Key Features

- **System-Wide Tor Routing:** Routes all PC applications—not just the browser—through **Tor 0.4.9** via a virtual network adapter (`Wintun` on Windows, `TUN + nftables` on Linux).
- **3-Relay Separation of Knowledge:** Traffic crosses `Guard → Middle → Exit` relays operated by independent volunteers. Torion runs no proprietary VPN servers and stores zero connection logs.
- **Fail-Closed Firewall Kill Switch:** Enforces an outbound firewall policy (`Windows Firewall` / `Linux nftables`) blocking all traffic outside Tor and the tunnel adapter. Optional **Persistent Kill Switch** (PRO) keeps traffic blocked even after disconnecting.
- **Zero Leaks Across DNS, IPv6 & WebRTC:** System-wide prevention of DNS, IPv6, and WebRTC leaks.
- **NetShield Local Filtering:** Blocks malware locally (Free) and full ads/trackers blocklists (PRO) before requests ever hit the network.
- **Censorship Circumvention:** Built-in **`obfs4` bridges** to bypass restrictive networks and ISP blocks.
- **Performance Optimizations on Tor:**
  - **Conflux** multi-path Tor transport enabled by default
  - Up to **64 parallel pre-built circuits**
  - Instant **QUIC-to-TCP** redirection and tuned tunnel buffers
- **Signed & Verifiable Builds:** Every Windows executable and library is Authenticode-signed and timestamped, with published **SHA-256 checksums** on the official website.

---

## Built-In Browser Privacy & Leak Test

On **[torionvpn.com](https://torionvpn.com/)**, you can run a live privacy check before and after connecting to verify:
- Public IP & Tor Exit Consensus check
- DNS resolver & IPv4/IPv6 leak test
- WebRTC STUN exposure
- HTTP headers, TLS, timezone/clock skew & browser fingerprinting (Canvas, WebGL, Audio, Fonts)

---

## Torion Free vs. Torion PRO

| Feature | Torion Free | Torion PRO (Optional) |
| :--- | :---: | :---: |
| **Price** | **0.00 EUR forever** | From **14.90 EUR** (3M) / **89.00 EUR** Lifetime |
| **All apps through 3 Tor relays** | ✅ | ✅ |
| **Fail-closed Kill Switch** | ✅ | ✅ (+ Persistent Kill Switch) |
| **DNS / IPv6 / WebRTC leak protection** | ✅ | ✅ |
| **`obfs4` anti-censorship bridges** | ✅ | ✅ |
| **NetShield protection** | Malware blocking | Full Ads, Trackers & Malware |
| **Exit Countries** | 3 countries | **50 countries** |
| **Accounts / Email required** | ❌ Zero | ❌ Zero (Anonymous key `TRON-XXXX-XXXX-XXXX`) |
| **Devices** | Unlimited | Up to **5 PCs** per key |

* **Anonymous Payment Methods (PRO):** Monero (`XMR`), Bitcoin (`BTC`), Litecoin (`LTC`), `USDT (TRC-20)`, or Card (`Stripe`).
* **Tor Project Pledge:** **5%** of every Torion PRO purchase is donated directly to the **Tor Project**.

---

## Download & Links

- **Official Website (EN):** [https://torionvpn.com/](https://torionvpn.com/)
- **Sito Ufficiale (IT):** [https://torionvpn.com/it/](https://torionvpn.com/it/)
- **Supported OS:** Windows 10 / 11 (`.exe` installer & portable `.zip`) · Linux 64-bit (`.deb` & `AppImage`)
- **Open Source Engine (C11):** [mzguardit/aurelia](https://github.com/mzguardit/aurelia)

---

<div align="center">
  <sub>Built on the Tor network · © 2026 Torion Systems</sub>
</div>
