
[简体中文](./README.md) | [English](./README_EN.md)

# AI Practical Guide

I share practical AI tutorials, account setup guides, subscription payment methods, network configuration tips, and troubleshooting solutions based on hands-on experience.

## Tutorial Index

| Category | Tutorial | Language |
| --- | --- | --- |
| AI Subscriptions | [How to Pay for AI Subscriptions with Chinese Bank Cards on iOS and Android](./guides/ai-subscription-payment.md) | Chinese |
| Network Configuration | [AI Network Troubleshooting & Static Residential IP Routing Guide](#network-guide) | English |
| Network Configuration | [How to Choose a Static IP: IP Reputation and Network Quality Guide](./guides/static-ip-selection-guide.md) | Chinese |
| Account Security | [Google Account Backup Codes: How to Sign In to Gmail After Losing Your Phone](./guides/google-backup-codes.md) | Chinese |

---
---

<a id="network-guide"></a>

## AI Network Troubleshooting & Static Residential IP Routing Guide

If you experience account restrictions, connection issues, frequent verification requests, or regional availability errors while using AI tools, your network environment is one of the factors worth checking.

This guide introduces chained proxy routing and practical IP quality checks.

### 1. Recommended Architecture: Chained Proxy

A chained proxy separates the initial connection from the final network exit.

```text
Local Device (Clash Verge / v2rayN)
    └── Entry Node
            └── Dedicated Static Residential IP
                    └── Destination Service
```

This configuration provides a consistent exit IP. Actual connection speed and reliability depend on the quality of both connections.

### 2. Prerequisites

#### Proxy Clients

- Windows / macOS: [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)
- Windows: [v2rayN](https://github.com/2dust/v2rayN)
- iOS: Shadowrocket
- Browser environment: RoxyBrowser

#### Network Exit

Consider the following factors when selecting a proxy:

- Dedicated or shared IP
- Residential or datacenter IP
- Connection stability
- ISP and geographic location
- IP reputation

Recommended resource:

- [Rola IP Residential Proxy](https://rola-ip.co/?code=622665GA)
- Referral code: `622665GA`

I recommend testing connection quality and compatibility before committing to a long-term plan.

### 3. IP Quality Checklist

#### IP Reputation

Check for known abuse records and blacklist entries:

- [IPjiance](https://ipjiance.com/)
- [ZO18](https://www.zo18.com/)

#### ISP and Network Type

Check the IP address, ISP, geographic location, and network classification:

- [PingIP](https://pingip.cn/)

#### Connection Testing

Check whether the destination website loads correctly, whether the connection remains stable, and whether unexpected verification requests occur.

IP testing results do not necessarily reflect the internal risk assessment of individual platforms.

### 4. Clash Verge Rev Configuration

Replace the placeholders with your actual proxy credentials and existing node names.

```yaml
proxies:
  - name: "US-Static-Residential"
    type: socks5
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

Select SOCKS5 or HTTP according to the protocol provided by your proxy service.

Keep your proxy credentials private.

### 5. Frequently Asked Questions

#### Do I need an expensive residential IP plan?

Not necessarily. Start with a suitable entry-level plan and evaluate its stability and compatibility before renewing.

#### What is the difference between static and dynamic residential IPs?

Static residential IPs are suitable for applications that require a consistent network exit.

Dynamic residential IPs are suitable for legitimate testing and data collection tasks that require different network exits.

#### Can a residential IP solve every AI account or performance issue?

No. Account status, platform policies, model availability, server load, and network conditions can all affect the user experience.

---

## Video Tutorials

### AI Subscription Payment Guide for iOS and Android

A hands-on tutorial demonstrating Apple Gift Card and Google Play subscription payment methods using a Chinese bank card.

- [YouTube](https://www.youtube.com/watch?v=HEb3j7YIFiI)
- [Bilibili](https://www.bilibili.com/video/BV13sUUzcEeg/)
- [Written Tutorial](./guides/ai-subscription-payment.md)

Currently available in Chinese.

---

## Useful Resources

| Resource | Website |
| --- | --- |
| ChatGPT | [chatgpt.com](https://chatgpt.com/) |
| Gemini | [gemini.google.com](https://gemini.google.com/) |
| Claude | [claude.ai](https://claude.ai/) |
| Apple US Gift Card | [Official Purchase Page](https://www.apple.com/shop/buy-giftcard/giftcard) |
| Google Play | [play.google.com](https://play.google.com/) |
| Rola IP | [Residential Proxy Service](https://rola-ip.co/?code=622665GA) |

Rola IP referral code: `622665GA`

The Rola IP link is an affiliate link.

---

## About This Repository

I'm fantaci. I share practical tutorials and solutions covering:

- AI tools and applications
- Account setup
- AI subscription payments
- Google account troubleshooting
- Network configuration
- ChatGPT, Gemini, and Claude troubleshooting

If you find these guides helpful, consider giving this repository a Star.

Questions and feedback are welcome through GitHub Issues.
