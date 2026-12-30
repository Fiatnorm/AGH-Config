# AGENTS.md

## 项目边界

- **AGH-Config** 是配套 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub) 的开源代理配置模板仓库，协议为 **GNU GPL v3.0 (`GPL-3.0-or-later`)**。
- 保持扁平化根目录，仅保留：`mihomo.ini`、`mihomo.yaml`、`singbox.json`、`README.md`、`AGENTS.md`、`LICENSE`。
- 严禁包含真实节点、订阅链接、UUID、密码或密钥。

## 共同架构

- **极简单分组**：仅保留 `Proxy`（`select`/`selector`，首项固定为 `Auto`）与 `Auto`（`url-test`/`urltest`，`https://www.gstatic.com/generate_204`，`5m`/`300s`，容差 `50ms`）。
- **分流顺序**：嗅探与 DNS 劫持 → 去广告（`REJECT`/`reject`）→ 局域网与私有地址（`DIRECT`）→（`singbox.json`：`clash_mode` `direct`/`global`）→ 反审查 / Google 域名（`Proxy`）→ 国内 DNS、大陆域名与 IP（`DIRECT`，带 `no-resolve`）→ 兜底 `Proxy`。
- **防 DNS 泄露**：远端纯 IP DoH（`8.8.8.8`、`1.1.1.1`）经 `Proxy` 作为默认兜底；直连纯 IP DoH（`1.12.12.12`、`223.5.5.5`）仅解析节点域名、大陆域名（及 `singbox.json` 联网检测/NTP）；私有域名走 `system`/`dns-local`；仅启用 IPv4 FakeIP `198.18.0.0/15`，关闭持久化（`store-fake-ip: false` / `store_fakeip: false`），禁用 DNS IPv6（禁 `fake-ip-range6` / `inet6_range`）。

## 模板规范

- **`mihomo.ini`**：
  - 仅用 `select` 与 `url-test`，确保兼容 `api.v1.mk` / `url.v1.mk` 的 `clash` 与 `singbox` 目标。
  - 去广告用 `217heidai/adblockfilters@dist/adblockloonlite.list`；禁引 Shadowrocket 格式的 `adblockclashlite.list`。
  - 私有域名与 12 条私有段内联（带 `,no-resolve`，排除 `198.18.0.0/15`）；禁引含带逗号正则的 `geosite/classical/private.list` 以及含 `198.18.0.0/15` 的 `geoip/classical/private.list`、`ACL4SSR/LocalAreaNetwork.list`。
  - 大陆域名保持轻量化，避免超过 10 万行列表导致公共后端超时。
- **`mihomo.yaml`**：
  - 兼容 Mihomo v1.18.0+；禁弃用字段（如 `global-client-fingerprint`）及仅 v1.19.19+ 支持的 `fake-ip-filter-mode: rule`。
  - 顶层顺序对齐 AGH：`mixed-port` → `allow-lan` → `mode` → `log-level` → `ipv6` → `unified-delay` → `tcp-concurrent` → `find-process-mode` → `external-controller` → `secret` →（可选 `keep-alive-interval`）→ `profile` → `geodata-mode`/`geo-auto-update`/`geo-update-interval`/`geox-url` → `sniffer` → `tun` → `dns` → `proxies` → `proxy-groups` → `rule-providers` → `rules`。
  - 安全默认：`allow-lan: false`、`secret: ""`、`ipv6: false`、`profile.store-fake-ip: false`、`tun.enable: false`（`mtu: 1500`，完整保留段）、`dns.listen: 127.0.0.1:1053`、`use-hosts: false`、`respect-rules: true`、`direct-nameserver-follow-policy: true`（置于 `direct-nameserver` 上方），DoH 标注 `#Proxy` / `#DIRECT`。
  - **禁用 `geoip-private`**：`MetaCubeX/meta-rules-dat` 的 `geoip/private.mrs` 含 `198.18.0.0/15`，保持 12 条内联私有段（带 `,no-resolve`）。
  - `dns.fake-ip-filter` 含 `geosite-private`、`geosite-connectivity-check` 及 NTP/STUN，默认不含 CN 规则集；`nameserver-policy` 含 `+.localhost`、`+.googleapis.cn,+.xn--ngstr-lra8j.com`、`geosite-private`、`geosite-google`。
- **`singbox.json`**：
  - 严格遵循 sing-box 1.12+ Schema：禁 `dns.servers[].address`、`address_resolver`、`address_strategy`、`dns.fakeip`、`dns.independent_cache`、`outbound: "any"`、`block`/`dns` 出站、`inbounds[].sniff`、`inet4_address` 及 1.14-only 的 `evaluate`/`respond`/`race`。
  - 顶层顺序：`log` → `experimental` → `inbounds` → `dns` → `outbounds` → `route`。
  - `cache_file.store_fakeip: false`；`tun-in` 设 `mtu: 1500` 与完整保留段，默认不设 `route_exclude_address_set: ["geoip-cn"]`。
  - `dns.rules` 中 `rule_set` 须与 `domain_suffix`/`domain_regex` 拆分（规避跨字段 AND）；顺序为 `localhost` 预定义 → 全局 `AAAA` 空 `NOERROR` → `adblock` → 单标签正则与私有后缀 / `geosite-private`（`dns-local`）→ `geosite-connectivity-check` 与联网检测/NTP（`dns-direct`）→ `clash_mode: direct` → STUN（`dns-remote`）→ `clash_mode: global`（`A` → FakeIP）→ Google CN / 反审查 / `geosite-google` → CN 域名 → 兜底 `A` FakeIP。`route.rules` 在 `geosite-private` 后同步 `clash_mode` 规则。
  - `dns.strategy: "ipv4_only"`；`route.default_domain_resolver: { "server": "dns-direct", "strategy": "prefer_ipv4" }`；远程 `.srs` 默认保留 `download_detour: "direct"`。

## 验证与 Git

- 修改配置后须校验：`mihomo.yaml` YAML 语法/顺序/零 `geoip-private`（若有内核运行 `mihomo -t`）、`singbox.json` JSON 语法/1.12+ Schema（若有内核运行 `sing-box check`）、`mihomo.ini` 规则格式及 `api.v1.mk`/`url.v1.mk` 双目标 HTTP 200、远程规则 URL HTTP 200。
- `README.md` 面向最终用户保持简洁，不堆砌内部审查细节与约定说明。
- 提交前检查 `git status` 与 `git diff`；仅在用户明确要求时推送至 `https://github.com/Fiatnorm/AGH-Config.git`。
