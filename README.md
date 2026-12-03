<div align="center">

# Surge Configuration

![Top Language](https://img.shields.io/github/languages/top/hsuyelin/surge-conf?style=flat-square)
![CI](https://img.shields.io/github/actions/workflow/status/hsuyelin/surge-conf/ci.yml?style=flat-square&label=CI)
![License](https://img.shields.io/github/license/hsuyelin/surge-conf?style=flat-square)

**English | [中文](README_CN.md)**

</div>

---

Auto-syncing Surge configuration with icons and rule sets from upstream sources.

## 📁 Directory Structure

```
surge-conf/
├── icons/              # Policy group icons
│   ├── apps/           # Application icons
│   ├── country/        # Country/region icons
│   ├── policy/         # Policy icons
│   └── private/        # Custom icons
├── rules/              # Rule sets
│   ├── adblock/        # Ad blocking
│   ├── ai/             # AI services
│   ├── apple/          # Apple services
│   ├── media/          # Streaming media
│   ├── social/         # Social & messaging
│   ├── gaming/         # Gaming platforms
│   ├── proxy/          # Proxy rules
│   └── private/        # Private rules
├── modules/            # Surge modules
│   ├── enhance/        # Enhancement modules
│   ├── adblock/        # Ad blocking modules
│   ├── utility/        # Utility modules
│   └── subtitle/       # Subtitle modules
├── build/              # Rust sync tools
├── surge.conf          # Template configuration
└── sync.sh             # Manual sync script
```

## 🚀 Usage

### Option 1: Fork and Auto-Sync

1. Fork this repository
2. GitHub Actions will auto-sync daily at 08:00 (UTC+8)
3. Use the raw URL of `surge.conf` in Surge

### Option 2: Clone and Manual Sync

```bash
git clone https://github.com/hsuyelin/surge-conf.git
cd surge-conf
./sync.sh
```

Requirements: [Rust](https://rustup.rs/)

## ⚙️ Configuration

Edit `surge.conf` and replace:
- `<YOUR_SUBSCRIPTION_URL>` with your proxy subscription link
- Add your proxies in `[Proxy]` section
- Add MITM certificate in `[MITM]` section

Rule sync deduplicates local rule sets in `surge.conf` `[Rule]` order, including `DOMAIN-KEYWORD` / `DOMAIN-SUFFIX` / `DOMAIN` and IP network containment. Entries that embed an inline policy (such as `DOMAIN-SUFFIX,example.com,reject` in a rule set) take part in the same coverage check by matcher, since first match decides the policy. Earlier specific rules and later broad rules both remain when removing either would change routing. Keep custom AI entries only inside `BEGIN/END LOCAL AI RULES` in `rules/ai/ai.conf`; upstream refresh preserves that section. `private-ai.conf` is no longer used. To normalize local rules without downloading: `cd build && cargo run --bin sync_rules -- --normalize-only`.

Anthropic fallbacks in `rules/ai/ai.conf` are `IP-CIDR,160.79.104.0/21,no-resolve`, `IP-CIDR6,2607:6bc0::/32,no-resolve`, and `IP-ASN,399358,no-resolve`, routed through AI. Keep IP rules at the end of the local AI section; sync appends this section after upstream domain rules. Per the [Surge IP rule manual](https://manual.nssurge.com/rules/ip.html), `no-resolve` skips unresolved domain requests rather than triggering DNS; IP literals and already-resolved destinations can still match. ASN matching uses Surge's bundled ASN database, updated with the app; clients without ASN support can use the two CIDR rules alone.

Apple Intelligence host rules live in `rules/ai/apple-intelligence.conf` and use the dedicated `Apple-AI` policy group. The profile loads `private-direct.conf` first, then Apple-AI, then the built-in SYSTEM set. Siri voice gateways `guzzoni.apple.com`, `siri.apple.com`, and `smoot.apple.com` (including subdomains), plus exact hosts `dejavu.apple.com` and `sequoia.apple.com`, are forced DIRECT in `private-direct.conf`. This also moves `seed.siri.apple.com` and `seed-sequoia.siri.apple.com` from Apple-AI to DIRECT. The profile merges `guzzoni.apple.com` into `skip-proxy` and the requested Siri, Smoot, and Push gateways into `always-real-ip`. The PCC suffix `app.apple.com` covers `ss-cleanup-proxy-prod.us-east-1m.app.apple.com`; its relay, issuer, ropes, and mask gateways use Apple-AI. The original three exact direct overrides (`cloud.oracle.com`, `e0jd6o67-xlcsnh92.bliibili.top`, and `push.pilix.app`) remain; `l5okyats-2lruf01f.biliblili.uk` uses Emby via `private-emby.conf`. Broad `apple.com`, `apple-dns.net`, and proxy suffix rules remain for other hosts; do not remove them to resolve narrower matches.

The general AI merge reuses existing `openai`, `claude`, and `alkalimakersuite-pa.clients6.google.com` keywords and Google AI suffixes rather than duplicating their coverage. New Lens, Gemini static-resource, LiveKit, and OpenAI resource entries live in the preserved local AI section. Five duplicate LiveKit / OpenAI resource rules were removed from generic Proxy; normalization removes upstream copies after sync. Rule sets inherit `AI` / `Apple-AI` from their profile references, without `{{{Policy}}}` placeholders.

The profile deliberately sets no `tun-included-routes`: per the [Surge manual](https://manual.nssurge.com/profile/general.html), the VIF already declares the default route and the option is only needed to publish smaller routes; listing private ranges there causes system issues. Surge warns whenever the key appears, including inside modules.

Regional and direct overrides live under `rules/private/` and are loaded with `RULE-SET` entries. Existing Emby, AI, Streaming, and DIRECT decisions take precedence; broad `co.uk` would shadow service rules and is omitted. `wonderegg.de` remains Emby, so no empty TW rule set is created. GitHub Actions runs `sync_rules` after checkout: it downloads upstream sets, normalizes the complete local set, then commits the resulting files.

The broad HK suffix override for `biliblili.uk` has been removed; its existing exact DIRECT and Emby rules remain.

Google routing lives in `rules/private/private-google.conf`: explicit `DOMAIN-SUFFIX` rules cover `google.com`, `googleapis.com`, `gstatic.com`, `googleusercontent.com`, `google.co`, and the enumerated `google.com.xx` / `google.co.xx` regional domains and their subdomains. No broad `google` keyword or substring wildcard is used; unrelated domains containing `google` keep their generic Proxy rules where present. Regional suffixes are listed individually, based on existing upstream rules and [Google's supported domains](https://www.google.com/supported_domains). The Google set loads after dedicated service rules (including AI, ad blocking, Discord and YouTube) but before generic Proxy rules; those service-specific routes retain precedence. Normalization removes covered upstream copies from `global.conf` after each sync.

`github.com`, `githubusercontent.com` and their subdomains use dedicated `DOMAIN-SUFFIX` rules in `rules/private/private-us.conf` (US), with no duplicate suffixes in `global.conf`. This US override also covers `api.github.com`, replacing its former AI route; normalization removes upstream copies after each sync.

`tv.apple.com` and its subdomains use `rules/private/private-streaming.conf`, loaded with the Streaming policy before SYSTEM and generic Apple rules; other Apple services and the general Streaming sets keep their existing routing order. `167.17.76.117` uses US via a single-address `/32,no-resolve` rule in `rules/private/private-us.conf`, without including neighboring IPs or triggering DNS for unresolved hostnames.

`modules/utility/appleCertBlock.sgmodule` blocks certificate status-check endpoints and appends hosts with `[MITM] hostname = %APPEND%`. Enabling it weakens certificate revocation checks; use only when the risk is understood.

`modules/enhance/googleOne.sgmodule` replaces `g1.ios.20tb.m.v2` with `com.google.GoogleMobile.30tb.m` only in responses to `https://one.google.com/ai?...`. Install it separately in Surge Modules using its [raw URL](https://raw.githubusercontent.com/hsuyelin/surge-conf/main/modules/enhance/googleOne.sgmodule), then enable it and MITM with a trusted Surge CA certificate. Requires Surge iOS 5.10.0+ / Mac 5.6.0+ (Core 20+). The module appends only `one.google.com` to the MITM host list, leaves routing unchanged, and does not change server-side subscription entitlements. Body Rewrite requires UTF-8 text and skips responses over 1 MB on iOS / 10 MB on macOS. This local module is not overwritten by upstream module sync.

## Inspect local routing rules

```bash
cd build
cargo run --bin check_rule -- chatgpt.com       # Hostname, IPv4 or IPv6
cargo run --bin check_rule -- --keyword cursor  # Search domain rule operands
cargo run --bin check_rule                     # Interactive input, one per line
```

The tool reports matching local rules in `surge.conf` order with their conf, line number and policy. Supported matchers: DOMAIN, DOMAIN-SUFFIX, DOMAIN-KEYWORD, DOMAIN-SET (plain domain lists), IP-CIDR and IP-CIDR6. Keyword search lists rules containing the term; it is not a traffic match. Built-in SYSTEM/LAN sets, external URLs, GeoIP/ASN and DNS-dependent IP rules for hostnames cannot be resolved offline. The first local match may therefore differ from Surge's effective route.
