[简体中文](./README.md) | [English](./README_EN.md)

# AI Tool Anti-Ban & Static Residential IP Routing Guide

If your **Claude, ChatGPT, Reddit, or TikTok** accounts keep getting flagged, rate-limited, or banned even with a proxy, the most common issue is a **dirty datacenter/shared IP**.

This repository provides a low-cost, reusable **chained proxy setup and a 3-step IP purity checklist** to eliminate most network-related account issues.

---

## 1. Recommended Architecture: Chained Proxy

Avoid hitting high-risk platforms directly with a shared entry node. Split your traffic into two hops:

```text
Local Device (Clash Verge / v2rayN)
    └──► Fast Entry Node (handles speed)
            └──► Dedicated Static Residential IP (clean, fixed exit)
                    └──► Claude / ChatGPT / Reddit / TikTok
```

**Why:** Keeps your connection fast while giving AI platforms a clean, fixed residential ISP exit IP.

---

## 2. Prerequisites

1. **Proxy Client (use the latest official release):**
   - Windows / macOS: [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) or [v2rayN](https://github.com/2dust/v2rayN)
   - iOS: Shadowrocket
   - Multi-account isolation: Roxybrowser / Antidetect browser

2. **Exit IP (Core):**
   - Look for **dedicated, static residential ISP (dual-ISP preferred), non-datacenter IP**.
   - Option used in this guide: [ROLA IP Static Residential Proxy](https://rola-ip.co/?code=622665GA) (*affiliate link; start with a monthly plan to test stability first*)

---

## 3. 3-Step IP Purity Check (Test Before Logging In)

1. **Blacklist check** (abuse/spam history):
   - `ipjiance.com`
   - `www.zo18.com`
2. **ISP type check** (confirm residential, not datacenter/hosting):
   - `pingip.cn`
3. **Real access test:**
   - Open Claude / ChatGPT / Reddit in an incognito window and check for frequent Cloudflare challenges or immediate blocks.

---

## 4. Clash Verge Rev Configuration Snippet

Replace `YOUR_EXIT_IP`, `YOUR_PORT`, `YOUR_USERNAME`, and `YOUR_PASSWORD` with your actual proxy credentials:

```yaml
proxies:
  - name: "US-Static-Residential"
    type: socks5 # or http
    server: YOUR_EXIT_IP
    port: YOUR_PORT
    username: YOUR_USERNAME
    password: YOUR_PASSWORD
    dialer-proxy: "Fast-Entry-Group"

proxy-groups:
  - name: "Fast-Entry-Group"
    type: select
    proxies:
      - YOUR_FAST_NODE

  - name: "AI-Dedicated-Exit"
    type: select
    proxies:
      - "US-Static-Residential"

rules:
  - DOMAIN-SUFFIX,anthropic.com,AI-Dedicated-Exit
  - DOMAIN-SUFFIX,claude.ai,AI-Dedicated-Exit
  - DOMAIN-SUFFIX,openai.com,AI-Dedicated-Exit
  - DOMAIN-SUFFIX,chatgpt.com,AI-Dedicated-Exit
  - DOMAIN-SUFFIX,reddit.com,AI-Dedicated-Exit
```

---

## 5. FAQ

- **Do I need an expensive plan?**
  No. Start with an entry-level monthly static residential IP to verify stability before renewing.
- **Static vs. Dynamic Residential IP?**
  Account warming, AI subscriptions, payments, fixed logins → **Static Residential IP**. Scraping, data collection, one-off testing → **Dynamic Residential IP**.

---

*Disclaimer: This repository only shares proxy routing concepts and IP quality checking methods. Please comply with local laws and platform terms of service.*
