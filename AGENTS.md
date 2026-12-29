# AGENTS.md

## 项目与边界

- **AGH-Config** 是配套 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub)（及 AGS / AGX 节点体系）的通用开源代理配置模板仓库，远程仓库为 `https://github.com/Fiatnorm/AGH-Config.git`。
- 保持扁平化根目录结构，仅保留核心文件：`mihomo.ini`、`mihomo.yaml`、`singbox.json`、`README.md`、`AGENTS.md`。不引入构建脚本或无意义的辅助目录。
- 所有模板均不得包含真实节点、订阅链接、UUID、密码或 API 密钥。

## 架构与策略组约定

- **极简单分组**：三个模板统一仅保留 `Proxy`（手动选择 `select` / `selector`，首项固定为 `Auto`）与 `Auto`（自动测速 `url-test` / `urltest`，`https://www.gstatic.com/generate_204`，`5m` / `300s`，容差 `50ms`），不新增地区/流媒体/AI/广告策略组。
- **Bypass China 优先级**：协议嗅探与 DNS 劫持 → 去广告（`REJECT` / `action: "reject"`）→ 局域网与私有地址（`DIRECT`）→ 反审查 / Google 关键海外域名（`Proxy`）→ 国内公共 DNS、大陆域名与大陆 IP（`DIRECT`，IP 规则带 `no-resolve`）→ 兜底 `Proxy`。
- **防 DNS 泄露**：
  - 远程 DoH 固定为纯 IP（`https://8.8.8.8/dns-query`、`https://1.1.1.1/dns-query`），经由 `Proxy` 出口查询，默认兜底必须为远程 DNS。
  - 直连 DoH 固定为纯 IP（`https://1.12.12.12/dns-query`、`https://223.5.5.5/dns-query`），仅用于解析代理节点域名与大陆域名；局域网与 `geosite-private` 域名统一交由 `system` / `dns-local` 本地解析，避免内网域名泄露至公共 DoH。
  - FakeIP 仅启用 IPv4 网段 `198.18.0.0/15`，禁用 DNS IPv6（`dns.ipv6: false` / `strategy: "ipv4_only"` / 拦截 `AAAA` 返回空 `NOERROR`），不得配置 `fake-ip-range6` 或 `inet6_range`。

## 内核规范与兼容约定

- **`mihomo.ini`**：
  - 仅使用 `select` 与 `url-test`，确保在 `api.v1.mk` / `url.v1.mk` 上同时兼容 `clash` 与 `singbox` 目标，不触发 AGH 回退至 `ACL4SSR_Online_Mini.ini`，并保证 AGH `pickPrimaryProxyGroup` 自动识别主策略组 `Proxy`。
  - 去广告使用纯 `DOMAIN-SUFFIX,<domain>` 格式的 `217heidai/adblockfilters@dist/adblockloonlite.list`；不得引入 Shadowrocket 格式的 `adblockclashlite.list`（含 `[Rule]` 与 `,REJECT-DROP`，会导致 Clash 非法四列规则与 sing-box HTTP 400）。
  - 局域网/私有域名与私有 IP 段保持内联，IP 规则均携带 `,no-resolve` 并排除 FakeIP 网段 `198.18.0.0/15`；不得重新引入含带逗号 `DOMAIN-REGEX` `{0,61}` 的 `geosite/classical/private.list`，也不得引入包含 `198.18.0.0/15`（或 `/16`）的 `geoip/classical/private.list`、`ACL4SSR/LocalAreaNetwork.list`。
  - 大陆域名规则保持轻量化，避免超过 10 万行的 classical 列表导致公共 Subconverter 超时。
- **`mihomo.yaml`**：
  - 兼容 Mihomo v1.18.0+；不使用 `global-client-fingerprint` 等已弃用字段；不要使用仅 v1.19.19+ 支持的 `fake-ip-filter-mode: rule`（保持 `blacklist`）。
  - 保持 `allow-lan: false`、`dns.listen: 127.0.0.1:1053`、`dns.use-hosts: false` 安全默认，开启 `respect-rules: true`、`direct-nameserver-follow-policy: true` 并为 DoH 标注 `#Proxy` / `#DIRECT`；`geosite-private` 与本地域名后缀走 `system`（与 AGH 热补丁及 `singbox.json` 对齐）。
  - `geodata-mode: true` 时保留 `geox-url`（指向 `testingcf.jsdelivr.net`）。
  - 顶层默认 `ipv6: false`；文档须明确区分 VPS 出站 IPv6（直接兼容）与节点入口字面量 IPv6（需将顶层 `ipv6` 设为 `true` 或在 AGH 热补丁下自动切换）。
- **`singbox.json`**：
  - 严格遵循 sing-box 1.12+ Schema：严禁使用 `dns.servers[].address`、`address_resolver`、`address_strategy`、`dns.fakeip`、`dns.independent_cache`（1.14+ 已弃用）、`outbound: "any"`、`block`/`dns` 出站、`inbounds[].sniff`、`inet4_address`。
  - DNS 规则中 `rule_set` 与 `domain_suffix` / `domain_regex` 必须拆分为独立规则，规避 sing-box 跨字段 AND 语义。
  - 远程规则集使用 `.srs` 二进制格式；为兼容 1.12 / 1.13，默认保留 `download_detour: "direct"`，并在 `README.md` 说明 1.14+ 迁移提示。
  - `geosite-google` 与 `geosite-private` 与 Mihomo 模板保持规则一致性。

## 验证

- 任何修改后必须校验：
  1. `mihomo.ini` 分节、规则格式、`,no-resolve`、零 `198.18.0.0/15`，并实测 `api.v1.mk` / `url.v1.mk` 的 `target=clash` 与 `target=singbox` 均返回 HTTP 200 且无非法 `DOMAIN-REGEX`、`REJECT-DROP` 或空条件规则。
  2. `mihomo.yaml` YAML 语法与零弃用字段（本机若装有 `mihomo` 则执行 `mihomo -t -f mihomo.yaml`）。
  3. `singbox.json` JSON 语法与 1.12+ Schema/零弃用字段（本机若装有 `sing-box` 则执行 `sing-box check -c singbox.json`）。
  4. 所有远程规则与 GeoData URL 返回 HTTP 200。
  5. 修改配置行为或兼容性说明时同步更新 `README.md`。

## Git 与安全约定

- 提交前执行 `git status` 与 `git diff` 核查，确保无敏感信息、临时文件或多余产物。
- 推送至 `https://github.com/Fiatnorm/AGH-Config.git` 与修改仓库元数据仅在用户明确要求时执行。
