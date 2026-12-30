# AGH-Config

**AGH-Config** 是一套简洁、高效、零弃用字段的通用代理配置模板，专为配套 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub) 订阅中心（以及 [Argo-Xray (AGX)](https://github.com/Fiatnorm/Argo-Xray) / [Argo-Singbox (AGS)](https://github.com/Fiatnorm/Argo-Singbox) 节点）设计，也可独立导入常见代理客户端使用。

全套模板统一采用 **Bypass China（绕过大陆）** 分流策略、**极简单分组（`Proxy` + `Auto`）** 与 **防 DNS 泄露（FakeIP + 纯 IP DoH + 禁用 DNS IPv6）** 架构，覆盖 Windows / macOS / Linux / Android / iOS 主流客户端。

## 项目结构

```text
AGH-Config/
├── mihomo.ini      # Subconverter 远程订阅配置（兼容 api.v1.mk / url.v1.mk 及 AGH）
├── mihomo.yaml     # Mihomo / Clash Meta / Concord 内核基础模板（.mrs 二进制规则集）
├── singbox.json    # sing-box 1.12+ 内核基础模板（.srs 二进制规则集，零弃用字段）
├── LICENSE         # GNU General Public License v3.0（与 Argo-Hub 保持一致）
├── AGENTS.md       # 维护与开发约定
└── README.md       # 使用说明、兼容说明与节点替换指南
```

## 内核版本要求

| 文件 | 适用内核 / 工具 | 最低版本要求 |
| --- | --- | --- |
| `mihomo.ini` | Subconverter（如 `https://api.v1.mk`、`https://url.v1.mk`） | 通用 Subconverter 规范（同时兼容 `clash` 与 `singbox` 目标） |
| `mihomo.yaml` | **Mihomo**（Clash Meta / Concord） | **v1.18.0+**（支持 `.mrs`、`respect-rules`、`proxy-server-nameserver`、`#Proxy`/`#DIRECT`） |
| `singbox.json` | **sing-box** | **1.12.0+**（严格采用 1.12+ 新版 Schema，**不兼容** 1.11 及更早版本，未使用 1.14-only 的 `evaluate`/`respond`/`race`） |

> **版本提示**：
> - `singbox.json` 已移除 `dns.servers[].address`、`address_resolver`、`address_strategy`、`dns.fakeip`、`dns.independent_cache`、`outbound: "any"`、`block`/`dns` 出站、`inbounds[].sniff`、`inet4_address` 等旧版或已弃用字段；在 sing-box **1.14+** 中若提示 `download_detour` 弃用，可按需迁移至 `http_clients` + `http_client`（为兼容 1.12 / 1.13，模板默认保留 `download_detour: "direct"`）。
> - `mihomo.yaml` 已省略在较新 Mihomo 中弃用的 `global-client-fingerprint`，避免启动警告；`fake-ip-filter-mode` 保持 `blacklist` 以兼容 v1.18+（不使用仅 v1.19.19+ 支持的 `rule`）。

## 核心设计

### 1. 极简单分组

- **`Proxy`**（手动选择 `select` / `selector`）：首选位固定为 **`Auto`**，其后为全部节点。
- **`Auto`**（自动测速 `url-test` / `urltest`）：每 5 分钟测试 `https://www.gstatic.com/generate_204`，容差 `50ms`，自动优选低延迟可用节点。
- **精简去广告**：通过 `REJECT` / `action: "reject"` 直接拦截广告域名，不额外暴露广告、地区、流媒体或 AI 等冗余策略组。

### 2. Bypass China 分流优先级

对齐 **Throne**、**V2RayN** 与 **AGH** 的 `Bypass China` 分流思路：

1. 协议嗅探（Sniff）与 DNS 劫持
2. 精简去广告（`217heidai/adblockfilters`）→ `REJECT`
3. 局域网与私有 IP / 本地域名（`lan`、`local`、`localdomain`、`localhost`、`home.arpa`、`geosite-private`）→ `DIRECT`（`mihomo.ini` 与 `mihomo.yaml` 均采用 12 条内联私有段并带 `,no-resolve`，明确排除含在 `geoip/private` 中的 FakeIP 网段 `198.18.0.0/15`）
4. （`singbox.json`）`clash_mode: direct` → `direct`、`clash_mode: global` → `Proxy`，与 `dns.rules` 同名模式联动
5. 反审查 / Google 关键海外域名（`category-anticensorship`、`google`、`googleapis.cn`、`xn--ngstr-lra8j.com`）→ `Proxy`
6. 国内公共 DNS IP、大陆域名（`geosite-cn`、`geolocation-cn`）及大陆 IP（`geoip-cn`）→ `DIRECT`（IP 规则均带 `no-resolve`）
7. 兜底策略（`MATCH` / `final`）→ `Proxy`

### 3. 防 DNS 泄露架构

- **默认 DNS**：远端 DoH（`https://8.8.8.8/dns-query`、`https://1.1.1.1/dns-query`），经由 `Proxy` 出口查询。
- **直连 DNS**：国内 DoH（`https://1.12.12.12/dns-query`、`https://223.5.5.5/dns-query`），仅用于解析**代理节点域名**、**大陆域名**（及 `singbox.json` 中的 `geosite-connectivity-check` 与 NTP）。
- **本地/内网 DNS**：`geosite-private` 及 `lan`/`local`/`localdomain`/`localhost`/`home.arpa`（`singbox.json` 另含单标签主机名正则 `^[a-z][a-z0-9_-]*$` 与 `localhost` 预定义规则）统一交由 `system`（Mihomo）或 `dns-local`（sing-box）解析，避免内网域名泄露至公共 DoH。
- **STUN 防泄露**：`mihomo.yaml` 将 STUN 加入 `fake-ip-filter`；`singbox.json` 将 STUN 显式路由至 `dns-remote`，防止 WebRTC/STUN 落入国内 DNS。
- **无回环解析**：所有 DoH 上游均使用纯 IP 地址，无需引导域名解析；Mihomo 同时显式标注 `#Proxy` / `#DIRECT`、关闭 `use-hosts: false`、将 `direct-nameserver-follow-policy: true` 置于 `direct-nameserver` 上方并开启 `respect-rules: true`（与 AGH 热补丁完全对齐）。
- **FakeIP 与缓存**：仅启用 IPv4 FakeIP 网段 `198.18.0.0/15`，默认关闭持久化（`store-fake-ip: false` / `store_fakeip: false`）防止重启后残留映射与规则变更冲突；过滤局域网、系统联网检测（`geosite-connectivity-check`）、NTP 与 STUN。
- **禁用 DNS IPv6**：全局 DNS 层屏蔽 `AAAA` 查询（`dns.ipv6: false` / `dns.strategy: "ipv4_only"`）并省略 IPv6 FakeIP 网段，规避双栈环境下的回退延迟与 DNS 泄露。

> **说明**：在 sing-box 1.12+ 中，单条 DNS 规则的 `server` 仅接受单个标签。`singbox.json` 已预置备用标签 `dns-remote-cf`（`1.1.1.1`）与 `dns-direct-ali`（`223.5.5.5`），如需切换只需修改对应规则的 `server` 字段即可。

### 4. 与 AGH 内置热补丁的刻意差异与权衡

| 项目 | 模板当前行为 | 与 AGH 内置热补丁差异及原因 |
| --- | --- | --- |
| **`geosite-google` 与 `adblock`** | `mihomo.yaml` 与 `singbox.json` 均保留 `geosite-google` 与精简去广告规则 | 模板侧增强项（AGH 热补丁仅补充反审查与 Google CN 关键域名，不强制注入广告规则） |
| **`singbox.json` `download_detour`** | 默认使用 `"direct"`（经由 `testingcf.jsdelivr.net`） | AGH 自动生成配置默认通过主代理组下载 `.srs`；本静态模板改用 `"direct"` 避免无可用节点时冷启动死循环，同时兼容 sing-box 1.12 / 1.13（1.14+ 可迁至 `http_clients`） |
| **`mihomo.yaml` `dns.fake-ip-filter`** | 默认不含 `rule-set:geosite-cn` / `rule-set:geosite-geolocation-cn` | 与 AGH 一致，避免国内域名建连前同步等待真实 DNS 查询；若个别国内 App / 游戏不接受 FakeIP，可取消 `mihomo.yaml` 中对应注释行自行加回 |
| **`singbox.json` `tun-in` 排除集合** | 默认不含 `route_exclude_address_set: ["geoip-cn"]` | 与 AGH 一致，确保全部流量经由 `route.rules` 统一处理（避免 `clash_mode: global` 或嗅探被系统路由层跳过）；若需在低性能设备上让国内 IP 直接绕过 TUN，可自行加回 `"route_exclude_address_set": ["geoip-cn"]`（权衡：会绕过全局模式与内核嗅探） |
| **`mihomo.yaml` `keep-alive-interval`** | 保留 `keep-alive-interval: 30` | 可选的 TCP 长连接保活优化，不影响分流与防泄露语义 |

## IPv6 兼容性说明（AGS / AGX）

针对 **Argo-Singbox (AGS)** 与 **Argo-Xray (AGX)** 可能涉及 IPv6 的常见场景，兼容性如下：

| 场景 | 含义 | `mihomo.ini` + AGH | `mihomo.yaml`（独立使用） | `singbox.json` |
| --- | --- | :---: | :---: | :---: |
| **节点服务端 IPv6 出站** | VPS 通过 `direct:ipv6` 或 `warp:ipv6` 访问目标站点 | ✅ 完全兼容 | ✅ 完全兼容 | ✅ 完全兼容 |
| **节点入口为 IPv6 字面量** | 优选 IP 或节点 `server` 为 `[2606:4700::1]:443` | ✅ AGH 自动开启顶层 `ipv6: true` | ⚠️ 需将顶层 `ipv6` 改为 `true` | ✅ 兼容（宿主具备 IPv6 路由即可直连） |
| **节点入口为纯 AAAA 域名** | 节点域名仅有 IPv6 记录、无 IPv4 记录 | ⚠️ 默认禁用 DNS IPv6 | ⚠️ 需开启 `ipv6` 与 `dns.ipv6` | ✅ 兼容（`default_domain_resolver.strategy: "prefer_ipv4"`） |

- 客户端向代理发送的是目标域名（或嗅探后的域名），实际解析与 IPv6 出站由 AGS / AGX 服务端完成，因此禁用客户端 DNS `AAAA` 不会影响服务端 `direct:ipv6` / `warp:ipv6` 正常工作。
- 如你直接通过 `api.v1.mk` 等后端使用 `mihomo.ini`（未经过 AGH 热补丁）且订阅里含有 IPv6 节点地址，请在客户端覆写中将顶层 `ipv6` 设为 `true`（保持 `dns.ipv6: false` 即可防泄露）。

## 配合 Argo-Hub (AGH) 使用

### 1. 设为 AGH 远程订阅配置（推荐）

登录你的 **AGH** 管理面板 → **Config** → 在 **订阅转换配置（`SUB_CONVERTER_CONFIG`）** 中填入：

```text
https://raw.githubusercontent.com/Fiatnorm/AGH-Config/main/mihomo.ini
```

（若国内拉取 GitHub Raw 较慢，也可替换为 `https://testingcf.jsdelivr.net/gh/Fiatnorm/AGH-Config@main/mihomo.ini`。）

**为什么推荐配合 AGH 使用？**
- `mihomo.ini` 仅使用 `select` 与 `url-test` 策略组，在 `api.v1.mk` / `url.v1.mk` 上可同时成功转换 **`clash`** 与 **`sing-box`** 目标，不会触发 AGH 回退至 `ACL4SSR_Online_Mini.ini` 或策略组类型不兼容错误。
- AGH 热补丁会自动识别主策略组 `Proxy`，为 Clash / Mihomo 订阅注入防 DNS 泄露 `dns`、`sniffer`、`tun` 与 `geox-url` 配置，并在节点含 IPv6 字面地址时自动开启顶层 `ipv6: true`；同时自动为 Sing-Box 订阅补齐 1.12+ 防泄露 DNS 与规则集。
- `mihomo.ini` 内联了本地域名与带 `,no-resolve` 的私有网段规则（排除 `198.18.0.0/15` FakeIP 网段，并避免 `geosite/classical/private.list` 中带逗号的 `DOMAIN-REGEX` `{0,61}` 触发 Subconverter 解析错误），去广告采用纯 `DOMAIN-SUFFIX` 格式的 `adblockloonlite.list`（避免 Shadowrocket 格式的 `adblockclashlite.list` 在 Clash 中产生非法 `REJECT-DROP` 列或在 sing-box 下报 `routing rule is missing its value.`）。

### 2. 独立使用 Subconverter（不经由 AGH）

```text
https://api.v1.mk/sub?target=clash&url=<URL_ENCODED_SUB_URL>&config=https://raw.githubusercontent.com/Fiatnorm/AGH-Config/main/mihomo.ini&emoji=true&list=false
```

> Subconverter `.ini` 仅控制策略组与规则。若不通过 AGH 热补丁，请配合 `mihomo.yaml` 的 `dns`、`sniffer`、`tun` 段落使用客户端 Merge / Override 功能，或将其设为自建后端的 `clash_rule_base`。

### 3. Mihomo 原生模板（`mihomo.yaml`）

1. 在 `proxies:` 中填入节点列表，或取消注释 `proxy-providers:` 并填入 AGH 订阅链接。
2. 安全默认：`allow-lan: false`、`dns.listen: 127.0.0.1:1053`、`secret: ""`、`profile.store-fake-ip: false`、`tun.enable: false`（默认仅开启 `mixed-port: 7890`；如需接管全局流量请按需将 `tun.enable` 改为 `true`；若需向非本机地址暴露 `external-controller`，务必先设置强密码 `secret`）。
3. 校验语法：

```bash
mihomo -t -f mihomo.yaml
```

### 4. sing-box 1.12+ 原生模板（`singbox.json`）

1. 将 `outbounds` 中的示例节点 `Node-Example` 替换为你的真实节点（可添加多个节点）。
2. 同步将所有节点 `tag` 加入 **`Proxy.outbounds`**（保持 `"Auto"` 在第一位）与 **`Auto.outbounds`**。
3. 校验语法：

```bash
sing-box check -c singbox.json
```

> **轻量设备提示**：`singbox.json` 默认使用完整版 `adblocksingbox.srs`（约 2.4 MB）。如果在手机、路由器等内存受限设备上运行，可将其 URL 替换为同源精简版 `https://testingcf.jsdelivr.net/gh/217heidai/adblockfilters@dist/adblocksingboxlite.srs`（约 49 KB）。

## 节点替换示例

### Mihomo（`mihomo.yaml`）

`Proxy` 与 `Auto` 已开启 `include-all: true`，只需在 `proxies:` 下填入节点即可自动纳入策略组：

```yaml
proxies:
  - name: "HK-01"
    type: vless
    server: hk01.example.com
    port: 443
    uuid: 00000000-0000-0000-0000-000000000000
    network: ws
    tls: true
    servername: example.com
    udp: true
  - name: "SG-01"
    type: ss
    server: sg01.example.com
    port: 443
    cipher: aes-256-gcm
    password: "YOUR_PASSWORD"
    udp: true
```

### sing-box 1.12+（`singbox.json`）

```json
"outbounds": [
  {
    "type": "selector",
    "tag": "Proxy",
    "outbounds": ["Auto", "HK-01", "SG-01"],
    "default": "Auto"
  },
  {
    "type": "urltest",
    "tag": "Auto",
    "outbounds": ["HK-01", "SG-01"],
    "url": "https://www.gstatic.com/generate_204",
    "interval": "5m",
    "tolerance": 50
  },
  {
    "type": "shadowsocks",
    "tag": "HK-01",
    "server": "hk01.example.com",
    "server_port": 443,
    "method": "aes-256-gcm",
    "password": "YOUR_PASSWORD"
  },
  {
    "type": "shadowsocks",
    "tag": "SG-01",
    "server": "sg01.example.com",
    "server_port": 443,
    "method": "aes-256-gcm",
    "password": "YOUR_PASSWORD"
  },
  {
    "type": "direct",
    "tag": "direct"
  }
]
```

## 规则来源与更新

所有远程规则集与 GeoData 默认通过 `testingcf.jsdelivr.net` 分发，兼顾国内直连可用性与自动更新：

- **MetaCubeX/meta-rules-dat**：`category-anticensorship`、`google`、`private`、`connectivity-check`、`cn`、`geolocation-cn`、`geoip-cn`（及 `geox-url` 中的 `.dat` / `.mmdb`；因 `geoip/private` 包含 FakeIP 网段 `198.18.0.0/15`，`mihomo.yaml` 与 `mihomo.ini` 均改为内联私有段）
- **217heidai/adblockfilters**：`adblockloonlite.list`、`adblockmihomolite.mrs`、`adblocksingbox.srs`（可选 `adblocksingboxlite.srs`）
- **ACL4SSR/ACL4SSR**：`ChinaDomain.list`、`ChinaCompanyIp.list`（用于 `mihomo.ini` 轻量化转换，避免大列表导致公共后端超时）

## 问题反馈

如遇到规则误杀、转换失败或内核兼容性问题，欢迎在 [GitHub Issues](https://github.com/Fiatnorm/AGH-Config/issues) 提交反馈。提交前请附上客户端/内核版本、使用的模板文件与复现步骤，**务必移除真实节点、密码、UUID 与私密订阅地址**。

## 致谢

- 感谢 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub)、[Argo-Xray (AGX)](https://github.com/Fiatnorm/Argo-Xray) 与 [Argo-Singbox (AGS)](https://github.com/Fiatnorm/Argo-Singbox) 提供配套订阅与节点体系。
- 感谢 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)、[217heidai/adblockfilters](https://github.com/217heidai/adblockfilters) 与 [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 提供持续维护的开源规则集。
- 感谢 **不良林**（`nodnsleak.ini`）、**Throne** 与 **v2rayN** 提供防 DNS 泄露与 Bypass China 分流思路参考。
- 感谢 **肥羊** 提供的 [sub-web-modify](https://github.com/youshandefeiyang/sub-web-modify) 与公共订阅转换后端（`api.v1.mk` / `url.v1.mk`）。

## 开源协议

本项目基于 [GNU General Public License v3.0 (GPL-3.0-or-later)](./LICENSE) 协议开源，与 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub) 保持一致。

## 免责声明

本项目仅供非营利的学习与技术交流使用，仅提供通用开源配置模板，不包含任何代理节点、订阅地址或网络服务。使用本项目须遵守所在地适用的法律法规；作者不对使用者的不当行为及其后果承担责任。
