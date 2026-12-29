
[简体中文](./README.md) | [English](./README_EN.md)

# AI Practical Guide｜AI 实操指南

专注于 AI 应用实操、账号注册、会员订阅、网络环境配置及常见报错排查。

分享个人实测经验、操作教程及可复用的解决方案，帮助用户降低 AI 工具的使用门槛。

## 教程目录

| 分类 | 教程内容 |
| --- | --- |
| 会员订阅 | [ChatGPT、Gemini、Claude 会员充值订阅教程｜国内银行卡支付｜苹果与安卓双端实测](./guides/ai-subscription-payment.md) |
| 网络环境 | [AI 工具防封与降智排查指南｜链式代理与静态住宅 IP](#network-guide) |
| 网络环境 | [静态 IP 怎么选？IP 纯净度与网络质量检测指南](guides/static-ip-selection-guide.md) |
| 谷歌账号 | [Google 账号备用验证码设置教程：手机丢失后如何登录 Gmail](./guides/google-backup-codes.md) | Chinese |

---

<a id="network-guide"></a>

## AI 工具防封与降智排查指南（链式代理 + 静态住宅 IP）

使用 Claude、ChatGPT、Reddit、TikTok 或海外支付工具时，即使已经配置代理，也可能遇到以下问题：

- 注册或订阅失败、账号受限、KYC 验证
- 回复速度变慢、频繁触发人机验证
- 提示 `Not available in your country` 或地区不支持

网络出口的稳定性、IP 类型及历史信誉是值得排查的因素，但并非所有账号异常或模型表现问题都由 IP 引起。

本文提供链式代理配置参考及 IP 质量自查方法。

### 一、推荐网络架构：链式代理

将网络连接划分为前置节点和固定出口两个部分：

```text
本地设备（Clash Verge / v2rayN）
    └── 前置节点（高速网络连接）
            └── 落地 IP（独享静态住宅 IP）
                    └── Claude / ChatGPT / Reddit / TikTok
```

该架构有助于维持出口 IP 的一致性，实际连接速度及稳定性取决于线路质量。

### 二、前置准备

#### 1. 代理客户端

建议使用官方最新版。

- Windows / macOS：[Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)
- Windows：[v2rayN](https://github.com/2dust/v2rayN)
- iOS：Shadowrocket
- 独立浏览器环境：RoxyBrowser

#### 2. 落地 IP

选购时可关注以下指标：

- IP 类型
- 是否独享
- 出口稳定性
- 地区及运营商信息
- 历史信誉

网络代理资源参考：

- [ROLA IP 静态住宅代理](https://rola-ip.co/?code=622665GA)
- 推荐码：`622665GA`

建议根据实际需求选择套餐，先测试连接质量及兼容性，再决定是否长期使用。

注：以上链接包含个人推广推荐码。

### 三、IP 质量三步自查

获取代理 IP 后，建议先进行以下检查。

#### 1. IP 黑名单检测

检查 IP 是否存在已知的黑名单或滥用记录。

- [IP检测](https://ipjiance.com/)
- [ZO18](https://www.zo18.com/)

#### 2. IP 类型检测

检查 IP 的运营商、地理位置及网络类型。

- [PingIP](https://pingip.cn/)

#### 3. 实际访问测试

使用浏览器访问目标网站，观察：

- 页面能否正常加载
- 是否频繁出现 Cloudflare 验证
- 网络连接是否稳定
- 是否存在异常访问提示

第三方 IP 检测结果仅供参考，不代表目标平台的实际风控判断。

### 四、Clash Verge Rev 链式代理参考配置

在 Clash Verge 配置文件中，可参考以下结构配置前置节点与落地 IP。

请将示例中的 IP、端口、账号、密码及节点名称替换为自己的实际参数。

```yaml
proxies:
  - name: "US-Static-Residential"
    type: socks5
    server: 你的落地IP
    port: 你的端口
    username: 你的账号
    password: 你的密码
    dialer-proxy: "前置高速节点组"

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

根据服务商提供的代理协议，选择对应的 `socks5` 或 `http` 类型。

在 `rules` 分流规则中，可参考以下域名配置：

```yaml
rules:
  - DOMAIN-SUFFIX,anthropic.com,AI-专用出口
  - DOMAIN-SUFFIX,claude.ai,AI-专用出口
  - DOMAIN-SUFFIX,openai.com,AI-专用出口
  - DOMAIN-SUFFIX,chatgpt.com,AI-专用出口
  - DOMAIN-SUFFIX,reddit.com,AI-专用出口
```

> 排查小贴士：
>
> - 如果配置完成后无法连接，优先检查 `dialer-proxy` 中的节点组名称是否与 `proxy-groups` 完全一致。
> - 根据客户端实际情况检查 TUN 模式、DNS 配置及浏览器代理插件是否存在冲突。
> - 请勿公开包含真实代理账号及密码的配置文件。

### 五、常见问题（FAQ）

#### 一定要购买价格很高的住宅 IP 吗？

不一定。建议先选择适合自身需求的入门套餐，测试网络稳定性及应用兼容性，再决定是否续费。

#### 动态住宅 IP 和静态住宅 IP 有什么区别？

静态住宅 IP 更适合需要长期保持固定网络出口的使用场景。

动态住宅 IP 更适合需要不同网络出口的合规测试及数据采集场景。

#### 更换住宅 IP 就一定能解决 AI 降智或封号问题吗？

不能保证。

账号状态、平台政策、模型版本、服务负载及网络环境等因素均可能影响实际使用体验。

---

## 视频教程

### 国内银行卡充值订阅 AI 会员

苹果与安卓双端实操，介绍 Apple 礼品卡及 Google Play 支付方案。

- [B站｜完整视频教程](https://www.bilibili.com/video/BV13sUUzcEeg/)
- [YouTube｜完整视频教程](https://www.youtube.com/watch?v=HEb3j7YIFiI)
- [GitHub｜完整图文教程](./guides/ai-subscription-payment.md)

---

## 常用资源

| 资源 | 链接 |
| --- | --- |
| ChatGPT | [官方网站](https://chatgpt.com/) |
| Gemini | [官方网站](https://gemini.google.com/) |
| Claude | [官方网站](https://claude.ai/) |
| Apple 美区礼品卡 | [官方购买页面](https://www.apple.com/shop/buy-giftcard/giftcard) |
| Google Play | [官方网站](https://play.google.com/) |
| Rola IP | [网络代理资源](https://rola-ip.co/?code=622665GA) |

Rola IP 推荐码：`622665GA`

---

## 关于本仓库

作者：fantaci

本仓库将持续更新以下内容：

- AI 应用实操教程
- AI 账号注册指南
- AI 会员充值与订阅
- Google 账号常见问题排查
- 海外网络环境配置
- ChatGPT、Gemini、Claude 常见报错解决方案
- AI 工具使用技巧

如果本文对你有帮助，欢迎 Star 本仓库。

如果在实际操作中遇到问题，欢迎通过 GitHub Issues 交流反馈。

---

## 免责声明

本仓库仅用于技术知识分享及个人实操经验记录，不保证所有教程适用于全部设备、账号、地区及网络环境。

请遵守所在地区法律法规及相关平台服务条款。

教程内容将根据平台政策及实际使用情况不定期更新。
