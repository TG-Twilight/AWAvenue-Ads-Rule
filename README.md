<div align="center">

**中文** · [English](/assets/README_en-US.md) · [官网 · CF](https://awavenue.top) · [官网 · EO](https://doc.awads.cc)

<br/>

# AWAvenue 秋风广告规则

<img src="https://img.jsdelivr.com/raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/assets/banner.webp" alt="AWAvenue" width="720">

<p><b>干掉所有无良广告<br>Eliminate All Malicious Ads</b></p>

<br/>

<img src="https://img.shields.io/github/stars/TG-Twilight/AWAvenue-Ads-Rule?style=for-the-badge&colorA=FFEBEB&colorB=FFD9DC&logo=github&logoColor=pink" alt="Stars">
<a href="https://t.me/AWAvenueAdsRule"><img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&colorA=DAE9FC&colorB=056DE8&label=%E9%A2%91%E9%81%93&logo=telegram&query=%24.data.totalSubs&url=https%3A%2F%2Fapi.spencerwoo.com%2Fsubstats%2F%3Fsource%3Dtelegram%26queryKey%3DAWAvenueAdsRule" alt="Telegram Channel"></a>
<a href="https://t.me/AWAvenueAdsChat"><img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&colorA=DAE9FC&colorB=056DE8&label=%E7%BE%A4%E8%81%8A&logo=telegram&query=%24.data.totalSubs&url=https%3A%2F%2Fapi.spencerwoo.com%2Fsubstats%2F%3Fsource%3Dtelegram%26queryKey%3DAWAvenueAdsChat" alt="Telegram Group"></a>
<a href="/assets/README_Update.md"><img src="https://img.shields.io/badge/%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97-FFD9DC?style=for-the-badge&labelColor=FFEBEB&logo=github&logoColor=pink" alt="更新日志"></a>
<a href="https://afdian.com/a/AdsRule" target="_blank"><img src="https://img.shields.io/badge/%E8%B5%9E%E5%8A%A9%E6%88%91-ffd700?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white&labelColor=ff9800" alt="赞助我"></a>

<br/>

<p>
  <a href="https://trendshift.io/repositories/221045?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-221045#achievements" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/refs/heads/main/assets/badges/trendshift-2026-09-zh.svg" alt="Trendshift 广告过滤列表 2026 年 9 月榜第一" width="250" height="55"></a>
  <a href="https://www.star-history.com/tg-twilight/awavenue-ads-rule"><img src="https://api.star-history.com/badge?repo=TG-Twilight/AWAvenue-Ads-Rule&theme=dark" alt="Star History 全球排名" width="195" height="55"></a>
</p>

</div>

---

## 关于

众多优秀广告规则的上游、开源社区中最棒的广告过滤器列表之一——在广告拦截、隐私保护与流量节省之间做到很好的平衡。

已进入 [AdGuard Home 内置列表](https://github.com/AdguardTeam/HostlistsRegistry)，下游还有 [v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)（`geosite:category-ads-all`）、[anti-AD](https://github.com/privacy-protection-tools/anti-AD) 等项目。

与其它动辄成千上万条的规则相比，秋风广告规则有着：

| 特点 | 说明 |
|:----:|------|
| 体积可控 | 极致体积控制，加载更快 |
| 命中率高 | 针对常见广告 SDK 与场景优化 |
| 硬件友好 | 路由器 / 低配设备也能轻松跑 |
| 部署简单 | 一次订阅，多端受益 |

订阅后你通常会明显感觉到：

- 烦人的「摇一摇」广告消失
- 订阅号列表、文中 / 文末广告流无法加载
- 自动播放的广告视频绝迹
- 电视盒子 / 智能电视开机广告消失
- 手机剩余空间多了一点（拦截广告资源下发）

相较于逐个 App 配置去广告，网络层过滤成本更低、覆盖更广（例如路由器部署），在无感过滤的同时尽量不影响正常使用。

> 截止 2026 年 12 月，可拦截提瓦特大陆现有九成以上的广告 SDK 内容。

> [!IMPORTANT]
> 提交 Issue / 进群反馈前，请先阅读 [常见问题](https://awavenue.top/Knowledge.html#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)，很多疑问已有说明。

---

## 工作原理

从**网络层**拦截应用中各类广告 SDK 与服务器的通信，阻止广告正常加载。

这与李x跳等无障碍点击类工具原理完全不同——**不支持**此类工具导入。

若订阅后仍见广告展示，或出现误杀，欢迎反馈。

---

## 订阅规则

适用于 **AdGuard Home / AdGuard / AdGuard DNS** 等支持 Adblock 语法的工具：

| 线路 | 链接 |
|:----:|------|
| GitHub Raw | [订阅地址](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/AWAvenue-Ads-Rule.txt) |
| 王富贵镜像（国内推荐） | [订阅地址](https://cdn.uura.cn/AWAvenue/AWAvenue-Ads-Rule.txt) |
| CXPLAY 镜像 | [订阅地址](https://script.cx.ms/awavenue/AWAvenue-Ads-Rule-Adguard.txt) |
| jsDelivr (gcore) | [订阅地址](https://gcore.jsdelivr.net/gh/TG-Twilight/AWAvenue-Ads-Rule@main/AWAvenue-Ads-Rule.txt) |

其他工具的格式见 → [官方网站 · 订阅规则](https://awavenue.top/Sub.html)

### 四种订阅方案

自 1.7.6-release 起，规则按性质分为**广告 / 隐私 / 不受欢迎**三类，并据此构建四种订阅：

| 方案 | 包含内容 | 适合情况 | AdGuard 订阅 |
|:----:|----------|----------|:------------:|
| 完整防护 | 广告＋隐私＋不受欢迎 | 默认完整体验 | [订阅地址](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/AWAvenue-Ads-Rule.txt) |
| 纯广告 | 仅广告 | 兼容与最小干预优先 | [订阅地址](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Adguard-Only.Ads.txt) |
| 广告＋不受欢迎 | 不包含隐私规则 | 希望保留统计与遥测 | [订阅地址](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Adguard-No.Privacy.txt) |
| 广告＋隐私 | 不包含不受欢迎规则 | 希望保留更新、推送和相关连接 | [订阅地址](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Adguard-No.Unwelcome.txt) |

其中「不受欢迎」指强制更新、P2P/PCDN、推送、云控下发一类——拦截它们不影响广告过滤效果，但可能影响对应功能，所以单独分了出来。

上表只列了 AdGuard 格式；其余工具（Clash、Quantumult X、hosts、Mosdns 等）的四种变体同样存在于 [`Filters/`](https://github.com/TG-Twilight/AWAvenue-Ads-Rule/tree/main/Filters) 目录，文件名规律为 `AWAvenue-Ads-Rule-<工具>-<变体>.<后缀>`。推荐直接用 [官网订阅生成器](https://awavenue.top/Sub.html) 按需生成，不必记文件名。

---

## 支持的工具

兼容绝大多数广告拦截 / 代理工具，例如：

| 类型 | 工具 |
|------|------|
| Adblock 语法 | [AdGuard (iOS/Android) / Home / DNS](https://awavenue.top/Sub.html?tool=adguard) 等（不含 AdGuard for Chrome） |
| Hosts | [AdAway、大圣净化](https://awavenue.top/Sub.html?tool=hosts) 等 |
| OpenWrt 等 | [MosDNS v5](https://awavenue.top/Sub.html?tool=mosdns)、[Dnsmasq](https://awavenue.top/Sub.html?tool=dnsmasq)、[SmartDNS](https://awavenue.top/Sub.html?tool=smartdns)、[广告屏蔽大师 Plus+、DNS 去广告](https://awavenue.top/Sub.html?tool=hosts) |
| 代理客户端 | [Clash / Mihomo](https://awavenue.top/Sub.html?tool=clashClassical)、[sing-box](https://awavenue.top/Sub.html?tool=singbox)、[Quantumult X](https://awavenue.top/Sub.html?tool=quantumultX)、[Shadowrocket](https://awavenue.top/Sub.html?tool=shadowrocket)、[Loon](https://awavenue.top/Sub.html?tool=loon)、[Surge / Surfboard](https://awavenue.top/Sub.html?tool=surgeRuleSet) 等 |
| 路由系统 | RouterOS [AdList](https://awavenue.top/Sub.html?tool=routerosAdlist)（7.15 起）/ [Script](https://awavenue.top/Sub.html?tool=routeros) |
| 其他 | [AdClose](https://awavenue.top/Sub.html?tool=adclose)、[Geosite](https://awavenue.top/Sub.html?tool=geosite) |

<details>
<summary><b>推荐的广告过滤工具</b></summary>

<br/>

- [**AdGuard Home**](https://github.com/AdguardTeam/AdGuardHome) — 装在路由器，较理想的过滤位置；秋风广告规则已进 AdGuard 官方列表，可在「从列表中选择」直接订阅  
- [**AdGuard**](https://adguard.com/) — Android / Windows / Mac / iOS  
- [**AdAway**](https://adaway.org/) — 基于 hosts 的 Android 开源拦截器  
- [**AdGuard DNS**](https://adguard-dns.io/en/welcome.html) — 自定义 DNS；规则已在 AdGuard DNS Filters 中  
- [**AdGuard Home for Root**](https://github.com/twoone-3/AdGuardHomeForRoot) — Magisk / KernelSU / APatch 版 AGH，自带秋风广告规则  
- [**AdClose**](https://github.com/zjyzip/AdClose) — Xposed 模块，hook 常见广告，内置秋风广告规则（感谢 @zjyzip）  
- [**geosite (@elysias123)**](https://github.com/elysias123/geosite) — 适用于 V2Ray / Xray / mihomo / hysteria / Trojan-Go / leaf 等；`geosite:category-ads-AWAvenueAdsRule` 分类里只有秋风广告规则，每天更新  

</details>

---

## 如何使用

请先阅读官方教程 → [**使用指南**](https://awavenue.top/Knowledge.html)

个人项目，随缘维护；欢迎 Issue 与 PR。有问题可到 [秋風がく山道](https://t.me/AWAvenueAdsChat) 礼貌询问。

---

## 赞助商

<p align="center">
  <a href="https://www.cloudflare.com/" target="_blank" title="Cloudflare提供快速、安全且可靠的全球网络与安全服务。">
    <img src="https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/refs/heads/main/assets/logo/CLOUDFLARE/card-cloudflare.svg" alt="Cloudflare" width="252" height="77" title="Cloudflare提供快速、安全且可靠的全球网络与安全服务。">
  </a>
  <a href="https://1password.com/" target="_blank" title="1Password提供安全、易用且支持多端同步的密码管理服务。">
    <img src="https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/refs/heads/main/assets/logo/1Password/card-1password.svg" alt="1Password" width="252" height="77" title="1Password提供安全、易用且支持多端同步的密码管理服务。">
  </a>
  <a href="https://xtyun.co/#/register?code=M1w4rjdl" target="_blank" title="XTCloud — 畅游世界，高速互联。">
    <img src="https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/refs/heads/main/assets/logo/XTCloud/card-xtcloud.svg" alt="XTCloud" width="252" height="77" title="XTCloud — 畅游世界，高速互联。">
  </a>
</p>

---

<details>
<summary><b>Star History</b>（随缘看，经常寄）</summary>

<br/>

<div align="center">

<a href="https://www.star-history.com/?repos=TG-Twilight%2FAWAvenue-Ads-Rule&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=TG-Twilight/AWAvenue-Ads-Rule&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=TG-Twilight/AWAvenue-Ads-Rule&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=TG-Twilight/AWAvenue-Ads-Rule&type=date&legend=top-left" />
  </picture>
</a>

</div>

</details>

---

<div align="center">

<img src="https://count.awavenue.top/get/@TG-Twilight?theme=booru-helltaker&darkmode=0" alt="Profile Views" width="520">

<sub>访问统计自 2024 年 6 月起 · 现已自托管，不会再寄了</sub>

<br/>

[GitHub](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)
·
[频道](https://t.me/AWAvenueAdsRule)
·
[群组](https://t.me/AWAvenueAdsChat)
·
[秋风塬上](https://awads.cc/)

</div>
