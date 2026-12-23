[简体中文](./README.md) | [English](./README_EN.md)

# AI 工具防封与降智排查指南（链式代理 + 静态住宅 IP）

很多人在使用 **Claude、ChatGPT、Reddit、TikTok** 或海外支付工具时，明明开了代理，还是会遇到：
- 刚注册/订阅就被封号、弹 KYC 验证
- 模型明显“降智”、回复变慢或频繁弹人机验证
- 提示 `Not available in your country` / 地区不支持

**核心原因通常是出口 IP 太脏**——多人共用的数据中心（机房）IP 或高频跳动的动态 IP，很容易被平台风控直接标记。

本仓库整理了一套低成本、可复用的 **链式代理配置思路 + IP 质量三步自查清单**，按步骤走完基本能排除 90% 的网络环境问题。

---

## 一、 推荐架构：链式代理（前置 + 静态住宅落地）

不要直接用普通机场节点硬怼高风控平台，推荐把流量拆成两段：

```text
本地设备（Clash Verge / v2rayN）
    └──► 前置节点（普通高速节点，负责出国速度）
            └──► 落地 IP（独享静态住宅 IP，负责高信任度出口）
                    └──► Claude / ChatGPT / Reddit / TikTok
```

这样做的好处：**速度不掉，出口固定且干净**，大幅降低异地登录和多人共用导致的封号风险。

---

## 二、 前置准备

1. **代理客户端（任选其一，建议用官方最新版）**
   - Windows / macOS：[Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) 或 [v2rayN](https://github.com/2dust/v2rayN)
   - iOS：Shadowrocket
   - 跨境多账号防关联：Roxybrowser / 指纹浏览器

2. **落地 IP（核心）**
   - 选购原则：**原生独享、静态住宅 ISP（尽量选双 ISP）、非机房段**。
   - 自用测试通道：[ROLA IP 静态住宅代理](https://rola-ip.co/?code=622665GA)（*注：含个人推广链接，按需测试即可，建议先开入门单月款跑通业务*）

---

## 三、 IP 质量三步自查（买完先测，别急着登号）

拿到任何代理 IP 后，建议先用这 3 步做一次体检：

1. **黑名单检测**（看 IP 有没有被拉黑、滥用记录）
   - `ipjiance.com`
   - `www.zo18.com`
2. **IP 类型检测**（确认是住宅/家宽 ISP，而不是机房/数据中心）
   - `pingip.cn`
3. **实际访问目标站点**
   - 用无痕窗口直接打开目标网站（如 Claude / ChatGPT / Reddit），观察是否频繁跳 Cloudflare 盾或直接拦截。

---

## 四、 Clash Verge Rev 链式代理参考配置片段

在 Clash Verge 的配置文件中，可以在 `proxies` 和 `proxy-groups` 里参考以下结构把落地住宅 IP 挂在前置节点后面（请将 `你的落地IP`、`端口`、`账号`、`密码` 替换为自己的真实参数）：

```yaml
proxies:
  - name: "US-Static-Residential"
    type: socks5 # 或 http，按服务商提供的协议填写
    server: 你的落地IP
    port: 你的端口
    username: 你的账号
    password: 你的密码
    dialer-proxy: "前置高速节点组" # 关键字段：指定走哪个前置节点

proxy-groups:
  - name: "前置高速节点组"
    type: select
    proxies:
      - 你的香港或日本或美国前置节点

  - name: "AI-专用出口"
    type: select
    proxies:
      - "US-Static-Residential"
```

然后在 `rules` 分流规则顶部加入需要走住宅 IP 的域名：

```yaml
rules:
  - DOMAIN-SUFFIX,anthropic.com,AI-专用出口
  - DOMAIN-SUFFIX,claude.ai,AI-专用出口
  - DOMAIN-SUFFIX,openai.com,AI-专用出口
  - DOMAIN-SUFFIX,chatgpt.com,AI-专用出口
  - DOMAIN-SUFFIX,reddit.com,AI-专用出口
```

> **排查小贴士**：
> - 如果配完连不上，优先检查 `dialer-proxy` 填写的节点组名称是否和 `proxy-groups` 里完全一致。
> - 客户端记得开启 **TUN 模式** 或确认浏览器没有装其他冲突的代理插件，避免 DNS 泄露。

---

## 五、 常见问题（FAQ）

- **Q：一定要买很贵的吗？**
  不需要，先拿低门槛的单月静态住宅 IP 把业务和配置跑通，确认不封号、不降智再续费。
- **Q：动态住宅 IP 和静态住宅 IP 怎么选？**
  养号、AI 订阅、海外支付、固定账号登录 → 选**静态住宅 IP**；爬虫、批量数据采集、一次性注册测试 → 选**动态住宅 IP**。

---

*免责声明：本仓库仅分享网络代理配置思路与 IP 质量检测方法，不提供任何违规内容。请遵守所在地区法律法规及目标平台服务条款。*
