<div align="center">

# Surge 配置

![Top Language](https://img.shields.io/github/languages/top/hsuyelin/surge-conf?style=flat-square)
![CI](https://img.shields.io/github/actions/workflow/status/hsuyelin/surge-conf/ci.yml?style=flat-square&label=CI)
![License](https://img.shields.io/github/license/hsuyelin/surge-conf?style=flat-square)

**[English](README.md) | 中文**

</div>

---

自动同步上游图标和规则集的 Surge 配置仓库。

## 📁 目录结构

```
surge-conf/
├── icons/              # 策略组图标
│   ├── apps/           # 应用图标
│   ├── country/        # 国家/地区图标
│   ├── policy/         # 策略图标
│   └── private/        # 自定义图标
├── rules/              # 规则集
│   ├── adblock/        # 广告拦截
│   ├── ai/             # AI 服务
│   ├── apple/          # 苹果服务
│   ├── media/          # 流媒体
│   ├── social/         # 社交通讯
│   ├── gaming/         # 游戏平台
│   ├── proxy/          # 代理规则
│   └── private/        # 私有规则
├── modules/            # Surge 模块
│   ├── enhance/        # 增强模块
│   ├── adblock/        # 去广告模块
│   ├── utility/        # 实用工具模块
│   └── subtitle/       # 字幕模块
├── build/              # Rust 同步工具
├── surge.conf          # 模板配置
└── sync.sh             # 手动同步脚本
```

## 🚀 使用方法

### 方式一：Fork 自动同步

1. Fork 本仓库
2. GitHub Actions 将在每天北京时间 08:00 自动同步
3. 在 Surge 中使用 `surge.conf` 的 raw URL

### 方式二：Clone 手动同步

```bash
git clone https://github.com/hsuyelin/surge-conf.git
cd surge-conf
./sync.sh
```

需要安装 [Rust](https://rustup.rs/)

## ⚙️ 配置说明

编辑 `surge.conf`，替换以下内容：
- 将 `<YOUR_SUBSCRIPTION_URL>` 替换为你的代理订阅链接
- 在 `[Proxy]` 区块添加你的代理
- 在 `[MITM]` 区块添加证书

规则同步会按 `surge.conf` 中 `[Rule]` 的顺序去重本地规则集；`DOMAIN-KEYWORD`、`DOMAIN-SUFFIX`、`DOMAIN` 及 IP 网段的包含关系也会处理。规则集中带内联策略的条目（如 `DOMAIN-SUFFIX,example.com,reject`）同样按匹配器参与覆盖判断，因为首条命中决定策略。较早的具体规则与较晚的宽泛规则会同时保留，以免改变其他域名的匹配结果。AI 自定义规则只放在 `rules/ai/ai.conf` 的 `BEGIN/END LOCAL AI RULES` 区间，刷新上游时会保留该区间；不再使用 `private-ai.conf`。仅执行本地去重（不下载）：`cd build && cargo run --bin sync_rules -- --normalize-only`。

Anthropic 的 IP 兜底规则位于 `rules/ai/ai.conf`：`IP-CIDR,160.79.104.0/21,no-resolve`、`IP-CIDR6,2607:6bc0::/32,no-resolve` 和 `IP-ASN,399358,no-resolve`，均使用 AI 策略。IP 规则放在本地 AI 区块末尾；同步时将整个区块追加到上游域名规则之后。按 [Surge IP 规则手册](https://manual.nssurge.com/rules/ip.html)，`no-resolve` 会跳过尚未解析的域名请求，不会为匹配主动触发 DNS；目标为 IP 或已有解析结果时仍可匹配。ASN 匹配使用 Surge 随应用更新的内置 ASN 数据库；不支持 ASN 的客户端可仅使用两条 CIDR 规则。

Apple Intelligence 的域名规则位于 `rules/ai/apple-intelligence.conf`，使用独立的 `Apple-AI` 策略组。配置依次加载 `private-direct.conf`、Apple-AI、内置 SYSTEM，使定制直连和 Apple Intelligence 优先于系统默认规则。Siri 核心语音网关 `guzzoni.apple.com`、`siri.apple.com`、`smoot.apple.com`（含子域名）及精确域名 `dejavu.apple.com`、`sequoia.apple.com` 在 `private-direct.conf` 中强制 DIRECT；`seed.siri.apple.com` 和 `seed-sequoia.siri.apple.com` 也由该直连后缀覆盖，不再走 Apple-AI。`surge.conf` 的 `skip-proxy` 已合并 `guzzoni.apple.com`，`always-real-ip` 已合并指定的 Siri、Smoot、Push 网关。PCC 的 `app.apple.com` 后缀覆盖 `ss-cleanup-proxy-prod.us-east-1m.app.apple.com`，相关中继、issuer、ropes 和 mask 网关继续走 Apple-AI。原有三条精确直连规则（`cloud.oracle.com`、`e0jd6o67-xlcsnh92.bliibili.top`、`push.pilix.app`）保留；`l5okyats-2lruf01f.biliblili.uk` 通过 `private-emby.conf` 使用 Emby 策略。`apple.com`、`apple-dns.net` 等宽泛后缀仍用于其他域名，不应为了消除具体域名的覆盖关系而删除。

通用 AI 合并沿用已有的 `openai`、`claude`、`alkalimakersuite-pa.clients6.google.com` 关键词及 Google AI 后缀规则，不重复添加已覆盖项；新增的 Lens、Gemini 静态资源、LiveKit 和 OpenAI 资源域名放在本地 AI 保留区。通用 Proxy 中五条重复的 LiveKit / OpenAI 资源规则已移除，同步后由去重流程继续清理。规则集使用引用处的 `AI` / `Apple-AI` 策略，不保留 `{{{Policy}}}` 模板占位符。

配置中刻意不设置 `tun-included-routes`：按 [Surge 手册](https://manual.nssurge.com/profile/general.html)，VIF 默认已是默认路由，该参数只用于额外声明更小的路由；在其中写入内网网段会导致系统问题。只要该键出现（包括出现在模块中），Surge 就会告警。

地区和直连定制规则保存在 `rules/private/` 并通过 `surge.conf` 的 `RULE-SET` 引用；已存在的 Emby、AI、Streaming、DIRECT 策略优先，因此未用 `co.uk` 等宽泛规则覆盖现有服务。`wonderegg.de` 保持 Emby，未创建空 TW 规则集。GitHub Actions 的 `sync_rules` 在下载上游规则后执行同一套去重，再提交最终规则文件。

不再使用 `biliblili.uk` 的宽泛 HK 后缀规则；其已有精确 DIRECT 和 Emby 规则保留。

Google 分流维护在 `rules/private/private-google.conf`：通过明确的 `DOMAIN-SUFFIX` 覆盖 `google.com`、`googleapis.com`、`gstatic.com`、`googleusercontent.com`、`google.co`，以及逐项列出的 `google.com.xx` / `google.co.xx` 地区域名及其子域名。不使用宽泛的 `google` 关键词或子串通配；其他包含 `google` 的域名保留原有通用 Proxy 规则（若有）。地区域名根据原有上游规则和 [Google 官方域名列表](https://www.google.com/supported_domains) 逐项列出。Google 规则集在 AI、广告拦截、Discord、YouTube 等专用服务之后、通用 Proxy 之前加载，专用服务仍优先；每次同步后的去重流程会移除 `global.conf` 中被覆盖的条目。

`github.com`、`githubusercontent.com` 及其子域名统一由 `rules/private/private-us.conf` 中对应的 `DOMAIN-SUFFIX` 规则分流至 US，`global.conf` 不再保留相同后缀规则。该 US 规则也覆盖 `api.github.com`，替代其原有 AI 分流；后续同步会通过去重移除上游重新带入的条目。

`signin.aws`、`aws.com` 及其子域名通过 `rules/private/private-us.conf` 分流至 US；`global.conf` 中重复的 `aws.com` 后缀规则已移除，后续同步会按规则顺序去重。

`tv.apple.com` 及其子域名放在 `rules/private/private-streaming.conf`，以 Streaming 策略加载，优先于 SYSTEM 和 Apple 通用规则；其他 Apple 服务和通用 Streaming 规则集的匹配顺序不变。`167.17.76.117` 通过 `rules/private/private-us.conf` 的单地址 `/32,no-resolve` 规则使用 US，不扩大到相邻 IP，也不为未解析的域名主动触发 DNS。

`modules/utility/appleCertBlock.sgmodule` 会拦截证书状态检查端点，并通过 `[MITM] hostname = %APPEND%` 添加主机名；启用后会削弱证书吊销状态检查，仅在了解风险时使用。

`modules/enhance/googleOne.sgmodule` 仅在 `https://one.google.com/ai?...` 的响应正文中，将 `g1.ios.20tb.m.v2` 替换为 `com.google.GoogleMobile.30tb.m`。在 Surge 模块中通过 [raw URL](https://raw.githubusercontent.com/hsuyelin/surge-conf/main/modules/enhance/googleOne.sgmodule) 单独安装并启用，同时开启 MITM 并信任 Surge CA 证书。要求 Surge iOS 5.10.0+ / Mac 5.6.0+（Core 20+）。模块只向解密列表追加 `one.google.com`，不改变分流策略，也不改变服务端订阅权益。正文须为 UTF-8 文本；超过 iOS 1 MB / macOS 10 MB 的响应会跳过修改。此本地模块不会被上游模块同步覆盖。

## 查询分流规则

```bash
cd build
cargo run --bin check_rule -- chatgpt.com       # 域名；也支持 IPv4 / IPv6
cargo run --bin check_rule -- --keyword cursor  # 搜索规则中包含该关键词的域名
cargo run --bin check_rule                     # 逐行交互输入域名或 IP
```

按 `surge.conf` 加载顺序列出所有命中的本地规则、所在 conf、行号及策略。支持 DOMAIN、DOMAIN-SUFFIX、DOMAIN-KEYWORD、DOMAIN-SET（纯域名列表）与 IP-CIDR/IP-CIDR6。关键词模式搜索规则内容，不等于实际流量匹配。只查询本地文件；内置 SYSTEM/LAN、外部 URL、GeoIP/ASN 数据库及域名的 DNS→IP 匹配会注明无法离线判断，因此“首个本地命中”不一定是 Surge 最终策略。
