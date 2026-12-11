# Loyalsoldier Rules (MRS)

## 检查与调度状态
- **工作流版本：** `v31`
- **最近检查时间：** 2026-12-12 07:07 (UTC+8) / 2026-12-11 23:07 UTC
- **触发方式：** 外部/手动触发（外部/手动触发，立即执行全量上游检查）
- **自动检查计划：** 每 `24` 小时检查一次（起始 `07:00` UTC+8，内置兜底心跳预计 `2026-12-13 07:18 (UTC+8)`（对应 2026-12-13 07:00 (UTC+8) 槽位）；如已配置外部调度将在目标时段提前准点触发）
- **重试退避策略：** 每周期最多自动重试 `3` 次（退避间隔 `1,2,4` 小时）
- **总规则文件数：** 30（其中 `.mrs` 二进制 26 个，另含自定义网页规则集的 `.YAML` / `.LIST`）

## 各来源状态与独立发布页导航
| 来源 | 检查结果 | 当前版本日期 | 最近检查时间 | 独立发布页 / 目录 |
| :--- | :--- | :--- | :--- | :---: |
| **Loyalsoldier/clash-rules (MRS)** | 已更新并发布 | 2026-12-12 07:07 (UTC+8) | 2026-12-12 07:07 (UTC+8) | [Release `clash-rules`](https://github.com/ix1911/clash-rules-mrs/releases/tag/clash-rules) · `clash-rules/` |
| **Loyalsoldier/v2ray-rules-dat (MRS)** | 已更新并发布 | 2026-12-12 07:07 (UTC+8) | 2026-12-12 07:07 (UTC+8) | [Release `v2ray-rules-dat`](https://github.com/ix1911/clash-rules-mrs/releases/tag/v2ray-rules-dat) · `v2ray-rules-dat/` |
| **Loyalsoldier/cn-blocked-domain (MRS)** | 无变更（跳过转换） | 2026-12-12 04:15 (UTC+8) | 2026-12-12 07:07 (UTC+8) | [Release `cn-blocked-domain`](https://github.com/ix1911/clash-rules-mrs/releases/tag/cn-blocked-domain) · `cn-blocked-domain/` |
| **OpenWrt DDNS Providers & Custom DDNS (YAML / LIST / MRS)** | 无变更（跳过转换） | 2026-12-12 04:33 (UTC+8) | 2026-12-12 07:07 (UTC+8) | [Release `ddns`](https://github.com/ix1911/clash-rules-mrs/releases/tag/ddns) · `ddns/` |
| **Charles Schwab Websites (YAML / LIST / MRS)** | 无变更（跳过转换） | 2026-12-12 04:15 (UTC+8) | 2026-12-12 07:07 (UTC+8) | [Release `schwab`](https://github.com/ix1911/clash-rules-mrs/releases/tag/schwab) · `schwab/` |

## 订阅线路说明（按来源分目录 / 独立 Release）
以下按各来源分别举例，将示例链接末尾的文件名替换为对应来源清单中的任意规则文件名（`.mrs` / `.YAML` / `.LIST`）即可使用：

### Loyalsoldier/clash-rules (MRS)（以 `direct.mrs` 为例）
- **GitHub Releases 直链（走代理首选，实时更新）：** https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/direct.mrs
- **GitHub Raw 直链（与孤儿分支强一致，实时更新）：** https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/direct.mrs
- **jsDelivr CDN 线路（直连友好，发布后自动尝试增量刷新缓存，受 CDN 限流与源站同步影响仍可能存在短时或最长约 12 小时缓存）：** https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/direct.mrs

### Loyalsoldier/v2ray-rules-dat (MRS)（以 `direct-list.mrs` 为例）
- **GitHub Releases 直链（走代理首选，实时更新）：** https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/direct-list.mrs
- **GitHub Raw 直链（与孤儿分支强一致，实时更新）：** https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/direct-list.mrs
- **jsDelivr CDN 线路（直连友好，发布后自动尝试增量刷新缓存，受 CDN 限流与源站同步影响仍可能存在短时或最长约 12 小时缓存）：** https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/direct-list.mrs

### Loyalsoldier/cn-blocked-domain (MRS)（以 `domains.mrs` 为例）
- **GitHub Releases 直链（走代理首选，实时更新）：** https://github.com/ix1911/clash-rules-mrs/releases/download/cn-blocked-domain/domains.mrs
- **GitHub Raw 直链（与孤儿分支强一致，实时更新）：** https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/cn-blocked-domain/domains.mrs
- **jsDelivr CDN 线路（直连友好，发布后自动尝试增量刷新缓存，受 CDN 限流与源站同步影响仍可能存在短时或最长约 12 小时缓存）：** https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/cn-blocked-domain/domains.mrs

### OpenWrt DDNS Providers & Custom DDNS (YAML / LIST / MRS)（以 `DDNS.MRS` 为例）
- **GitHub Releases 直链（走代理首选，实时更新）：** https://github.com/ix1911/clash-rules-mrs/releases/download/ddns/DDNS.MRS
- **GitHub Raw 直链（与孤儿分支强一致，实时更新）：** https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/ddns/DDNS.MRS
- **jsDelivr CDN 线路（直连友好，发布后自动尝试增量刷新缓存，受 CDN 限流与源站同步影响仍可能存在短时或最长约 12 小时缓存）：** https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/ddns/DDNS.MRS

### Charles Schwab Websites (YAML / LIST / MRS)（以 `schwab.MRS` 为例）
- **GitHub Releases 直链（走代理首选，实时更新）：** https://github.com/ix1911/clash-rules-mrs/releases/download/schwab/schwab.MRS
- **GitHub Raw 直链（与孤儿分支强一致，实时更新）：** https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/schwab/schwab.MRS
- **jsDelivr CDN 线路（直连友好，发布后自动尝试增量刷新缓存，受 CDN 限流与源站同步影响仍可能存在短时或最长约 12 小时缓存）：** https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/schwab/schwab.MRS

## 规则来源与文件清单

### 1. Loyalsoldier/clash-rules (MRS)
- **状态：** 已于 **2026-12-12 07:07 (UTC+8)** 检查上游并检测到变更，**已完成 MRS 转换与发布**，当前版本日期为：**2026-12-12 07:07 (UTC+8) / 2026-12-11 23:07 UTC**
- **来源：** https://github.com/Loyalsoldier/clash-rules
- **独立发布页：** https://github.com/ix1911/clash-rules-mrs/releases/tag/clash-rules
- **说明：** 规则来源于 Loyalsoldier/clash-rules（上游每天北京时间 06:30 自动构建），转换为 .mrs 二进制规则集后适用于 Mihomo（Clash.Meta）内核及各 GUI 客户端（clash-verge-rev、clash-party、clashmi、Clash Meta for Android、OpenClash 等）。

| MRS 文件 | 类型 | 条目数 | 大小 | 说明与原始文件 | 订阅地址 |
| :--- | :---: | ---: | ---: | :--- | :---: |
| `direct.mrs` | `domain` | 108,681 | 507.8 KB | 直连域名列表（[direct.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/direct.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/direct.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/direct.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/direct.mrs) |
| `proxy.mrs` | `domain` | 27,305 | 194.5 KB | 代理域名列表（[proxy.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/proxy.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/proxy.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/proxy.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/proxy.mrs) |
| `reject.mrs` | `domain` | 212,490 | 2.0 MB | 广告域名列表（[reject.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/reject.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/reject.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/reject.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/reject.mrs) |
| `private.mrs` | `domain` | 132 | 781 B | 私有网络专用域名列表（[private.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/private.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/private.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/private.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/private.mrs) |
| `apple.mrs` | `domain` | 165 | 1.6 KB | Apple 在中国大陆可直连的域名列表（[apple.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/apple.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/apple.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/apple.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/apple.mrs) |
| `icloud.mrs` | `domain` | 53 | 575 B | iCloud 域名列表（[icloud.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/icloud.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/icloud.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/icloud.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/icloud.mrs) |
| `google.mrs` | `domain` | 112 | 1.4 KB | [慎用] Google 在中国大陆可直连的域名列表（[google.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/google.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/google.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/google.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/google.mrs) |
| `gfw.mrs` | `domain` | 4,489 | 34.4 KB | GFWList 域名列表（[gfw.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/gfw.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/gfw.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/gfw.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/gfw.mrs) |
| `greatfire.mrs` | `domain` | 12 | 223 B | GreatFire 域名列表（[greatfire.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/greatfire.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/greatfire.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/greatfire.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/greatfire.mrs) |
| `tld-not-cn.mrs` | `domain` | 817 | 4.3 KB | 非中国大陆使用的顶级域名列表（[tld-not-cn.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/tld-not-cn.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/tld-not-cn.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/tld-not-cn.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/tld-not-cn.mrs) |
| `telegramcidr.mrs` | `ipcidr` | 12 | 145 B | Telegram 使用的 IP 地址列表（[telegramcidr.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/telegramcidr.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/telegramcidr.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/telegramcidr.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/telegramcidr.mrs) |
| `lancidr.mrs` | `ipcidr` | 28 | 236 B | 局域网 IP 及保留 IP 地址列表（[lancidr.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/lancidr.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/lancidr.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/lancidr.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/lancidr.mrs) |
| `cncidr.mrs` | `ipcidr` | 5,431 | 24.2 KB | 中国大陆 IP 地址列表（[cncidr.txt](https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/cncidr.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/clash-rules/cncidr.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/clash-rules/cncidr.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/clash-rules/cncidr.mrs) |

**其他原文件（非 MRS，请直接引用上游地址）：**
- **applications.txt**：https://raw.githubusercontent.com/Loyalsoldier/clash-rules/release/applications.txt  
  需要直连的常见软件列表（`classical` 进程规则，MRS 格式不支持，请直接引用上游原文件并设置 `behavior: classical`）

### 2. Loyalsoldier/v2ray-rules-dat (MRS)
- **状态：** 已于 **2026-12-12 07:07 (UTC+8)** 检查上游并检测到变更，**已完成 MRS 转换与发布**，当前版本日期为：**2026-12-12 07:07 (UTC+8) / 2026-12-11 23:07 UTC**
- **来源：** https://github.com/Loyalsoldier/v2ray-rules-dat
- **独立发布页：** https://github.com/ix1911/clash-rules-mrs/releases/tag/v2ray-rules-dat
- **说明：** 规则来源于 Loyalsoldier/v2ray-rules-dat（上游每天北京时间 06:00 自动构建）。转换为 .mrs 时已自动将裸域名与 `domain:` 规范为 `+.` 后缀匹配、`full:` 转为精确匹配、自动完成 IDN Punycode 转码，并过滤 MRS 不支持的 `regexp:` / `keyword:` / `include:` 条目。

| MRS 文件 | 类型 | 条目数 | 大小 | 说明与原始文件 | 订阅地址 |
| :--- | :---: | ---: | ---: | :--- | :---: |
| `direct-list.mrs` | `domain` | 108,681 | 507.8 KB | 直连域名列表（[direct-list.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/direct-list.txt)） · 已过滤 8 条非 MRS 规则 | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/direct-list.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/direct-list.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/direct-list.mrs) |
| `proxy-list.mrs` | `domain` | 27,305 | 194.5 KB | 代理域名列表（[proxy-list.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/proxy-list.txt)） · 已过滤 151 条非 MRS 规则 | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/proxy-list.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/proxy-list.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/proxy-list.mrs) |
| `reject-list.mrs` | `domain` | 212,490 | 2.0 MB | 广告域名列表（[reject-list.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/reject-list.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/reject-list.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/reject-list.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/reject-list.mrs) |
| `china-list.mrs` | `domain` | 107,908 | 505.3 KB | @felixonmars/dnsmasq-china-list 中国大陆可直连域名列表（[china-list.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/china-list.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/china-list.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/china-list.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/china-list.mrs) |
| `apple-cn.mrs` | `domain` | 165 | 1.3 KB | Apple 在中国大陆可直连的域名列表（[apple-cn.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/apple-cn.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/apple-cn.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/apple-cn.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/apple-cn.mrs) |
| `google-cn.mrs` | `domain` | 112 | 1.2 KB | Google 在中国大陆可直连的域名列表（[google-cn.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/google-cn.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/google-cn.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/google-cn.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/google-cn.mrs) |
| `gfw.mrs` | `domain` | 4,489 | 34.4 KB | GFWList 域名列表（[gfw.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/gfw.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/gfw.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/gfw.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/gfw.mrs) |
| `win-spy.mrs` | `domain` | 347 | 2.7 KB | Windows 操作系统使用的隐私跟踪域名列表（[win-spy.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-spy.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/win-spy.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/win-spy.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/win-spy.mrs) |
| `win-update.mrs` | `domain` | 538 | 2.2 KB | Windows 操作系统使用的系统升级域名列表（[win-update.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-update.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/win-update.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/win-update.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/win-update.mrs) |
| `win-extra.mrs` | `domain` | 399 | 3.6 KB | Windows 操作系统使用的附加隐私跟踪域名列表（[win-extra.txt](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-extra.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/v2ray-rules-dat/win-extra.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/v2ray-rules-dat/win-extra.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/v2ray-rules-dat/win-extra.mrs) |

**其他原文件（非 MRS，请直接引用上游地址）：**
- **geoip.dat**：https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat  
  GeoIP 数据库原文件（二进制 `.dat`，直接引用上游地址即可）
- **geosite.dat**：https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geosite.dat  
  GeoSite 数据库原文件（二进制 `.dat`，直接引用上游地址即可）

### 3. Loyalsoldier/cn-blocked-domain (MRS)
- **状态：** 已于 **2026-12-12 07:07 (UTC+8)** 检查了上游，**无变更**（跳过转换），当前版本日期为：**2026-12-12 04:15 (UTC+8) / 2026-12-11 20:15 UTC**
- **来源：** https://github.com/Loyalsoldier/cn-blocked-domain
- **独立发布页：** https://github.com/ix1911/clash-rules-mrs/releases/tag/cn-blocked-domain
- **说明：** 规则来源于 Loyalsoldier/cn-blocked-domain，通过 GreatFire Analyzer 的 JSON API（https://en.greatfire.org/api/tags?status=blocked）获取在中国大陆被屏蔽的域名和 IP 地址，并进行校验、去重与聚合。

| MRS 文件 | 类型 | 条目数 | 大小 | 说明与原始文件 | 订阅地址 |
| :--- | :---: | ---: | ---: | :--- | :---: |
| `domains.mrs` | `domain` | 35,696 | 223.5 KB | 中国大陆被屏蔽域名列表（[domains.txt](https://raw.githubusercontent.com/Loyalsoldier/cn-blocked-domain/release/domains.txt)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/cn-blocked-domain/domains.mrs) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/cn-blocked-domain/domains.mrs) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/cn-blocked-domain/domains.mrs) |
| `ip.mrs` | `ipcidr` | 0 | - | 中国大陆被屏蔽 IP 地址列表（[ip.txt](https://raw.githubusercontent.com/Loyalsoldier/cn-blocked-domain/release/ip.txt)） | 本次检查上游无有效条目 |
| `deduplicated-domains.mrs` | `domain` | 0 | - | 因父域名已存在而被移除的子域名（[deduplicated-domains.txt](https://raw.githubusercontent.com/Loyalsoldier/cn-blocked-domain/release/deduplicated-domains.txt)） | 本次检查上游无有效条目 |

### 4. OpenWrt DDNS Providers & Custom DDNS (YAML / LIST / MRS)
- **状态：** 已于 **2026-12-12 07:07 (UTC+8)** 检查了上游，**无变更**（跳过转换），当前版本日期为：**2026-12-12 04:33 (UTC+8) / 2026-12-11 20:33 UTC**
- **来源：** https://raw.githubusercontent.com/openwrt/packages/master/net/ddns-scripts/files/usr/share/ddns/list
- **独立发布页：** https://github.com/ix1911/clash-rules-mrs/releases/tag/ddns
- **说明：** 实时拉取 OpenWrt 官方仓库（`openwrt/packages` 中 `ddns-scripts` 的 `list` 与 `default/*.json` 动态 DNS 服务商清单）并与自定义域名合并去重，同步生成符合标准规则格式的 `DDNS.YAML`（Mihomo/Clash domain 规则集）、`DDNS.LIST`（`DOMAIN-SUFFIX` 通用列表）与 `DDNS.MRS`（Mihomo 二进制规则集）。

| 规则文件 | 类型 | 条目数 | 大小 | 说明与原始文件 | 订阅地址 |
| :--- | :---: | ---: | ---: | :--- | :---: |
| `DDNS.YAML` | `domain (yaml)` | 81 | 1.5 KB | Mihomo / Clash YAML 域名规则集（`payload:` + `'+.domain'` 格式）（[OpenWrt DDNS Providers & Custom DDNS + 自定义列表](https://raw.githubusercontent.com/openwrt/packages/master/net/ddns-scripts/files/usr/share/ddns/list)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/ddns/DDNS.YAML) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/ddns/DDNS.YAML) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/ddns/DDNS.YAML) |
| `DDNS.LIST` | `classical (list)` | 81 | 2.0 KB | 通用文本规则列表（`DOMAIN-SUFFIX,domain` / `DOMAIN,domain` 格式，适用 Clash / Surge / Shadowrocket / Quantumult X）（[OpenWrt DDNS Providers & Custom DDNS + 自定义列表](https://raw.githubusercontent.com/openwrt/packages/master/net/ddns-scripts/files/usr/share/ddns/list)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/ddns/DDNS.LIST) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/ddns/DDNS.LIST) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/ddns/DDNS.LIST) |
| `DDNS.MRS` | `domain (mrs)` | 81 | 734 B | Mihomo 二进制规则集（由 `DDNS.YAML` 直接编译，与 YAML/LIST 条目完全一致）（[OpenWrt DDNS Providers & Custom DDNS + 自定义列表](https://raw.githubusercontent.com/openwrt/packages/master/net/ddns-scripts/files/usr/share/ddns/list)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/ddns/DDNS.MRS) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/ddns/DDNS.MRS) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/ddns/DDNS.MRS) |

### 5. Charles Schwab Websites (YAML / LIST / MRS)
- **状态：** 已于 **2026-12-12 07:07 (UTC+8)** 检查了上游，**无变更**（跳过转换），当前版本日期为：**2026-12-12 04:15 (UTC+8) / 2026-12-11 20:15 UTC**
- **来源：** https://www.schwab.com/other-sites
- **独立发布页：** https://github.com/ix1911/clash-rules-mrs/releases/tag/schwab
- **说明：** 实时抓取 Charles Schwab 官方关联站点页面（schwab.com/other-sites）正文区域名并与自定义补充网址合并去重，同步生成符合标准规则格式的 `schwab.YAML`、`schwab.LIST` 与 `schwab.MRS`。

| 规则文件 | 类型 | 条目数 | 大小 | 说明与原始文件 | 订阅地址 |
| :--- | :---: | ---: | ---: | :--- | :---: |
| `schwab.YAML` | `domain (yaml)` | 8 | 209 B | Mihomo / Clash YAML 域名规则集（`payload:` + `'+.domain'` 格式）（[Charles Schwab Websites + 自定义列表](https://www.schwab.com/other-sites)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/schwab/schwab.YAML) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/schwab/schwab.YAML) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/schwab/schwab.YAML) |
| `schwab.LIST` | `classical (list)` | 8 | 248 B | 通用文本规则列表（`DOMAIN-SUFFIX,domain` / `DOMAIN,domain` 格式，适用 Clash / Surge / Shadowrocket / Quantumult X）（[Charles Schwab Websites + 自定义列表](https://www.schwab.com/other-sites)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/schwab/schwab.LIST) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/schwab/schwab.LIST) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/schwab/schwab.LIST) |
| `schwab.MRS` | `domain (mrs)` | 8 | 179 B | Mihomo 二进制规则集（由 `schwab.YAML` 直接编译，与 YAML/LIST 条目完全一致）（[Charles Schwab Websites + 自定义列表](https://www.schwab.com/other-sites)） | [Releases](https://github.com/ix1911/clash-rules-mrs/releases/download/schwab/schwab.MRS) · [Raw](https://raw.githubusercontent.com/ix1911/clash-rules-mrs/release/schwab/schwab.MRS) · [CDN](https://cdn.jsdelivr.net/gh/ix1911/clash-rules-mrs@release/schwab/schwab.MRS) |
