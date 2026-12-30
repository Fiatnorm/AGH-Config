# AGH-Config

AGH-Config 提供配套 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub)（及 [Argo-Singbox](https://github.com/Fiatnorm/Argo-Singbox)、[Argo-Xray](https://github.com/Fiatnorm/Argo-Xray)）的开源代理配置模板，也可独立导入常见客户端使用。

## 模板与版本要求

| 文件 | 用途 | 适用版本 |
| --- | --- | --- |
| [mihomo.ini](mihomo.ini) | Subconverter 远程订阅配置（支持 `clash` 与 `singbox` 目标） | `api.v1.mk` / `url.v1.mk` 等通用后端 |
| [mihomo.yaml](mihomo.yaml) | Mihomo 内核基础模板（`.mrs` 二进制规则集） | Mihomo v1.18.0+ |
| [singbox.json](singbox.json) | sing-box 内核基础模板（`.srs` 二进制规则集） | sing-box 1.12.0+ |

## 设计要点

- **极简单分组**：仅保留 `Proxy`（手动选择，首项固定为 `Auto`）和 `Auto`（自动测速，每 5 分钟检测 `generate_204`，容差 `50ms`）。
- **绕过大陆分流**：嗅探与 DNS 劫持 → 精简去广告（`REJECT`）→ 局域网与私有地址（`DIRECT`）→ 反审查与 Google 域名（`Proxy`）→ 国内 DNS、大陆域名与大陆 IP（`DIRECT`，IP 规则带 `no-resolve`）→ 兜底走 `Proxy`。
- **防 DNS 泄露**：远端纯 IP DoH（`8.8.8.8` / `1.1.1.1`）经 `Proxy` 查询作为默认兜底；直连纯 IP DoH（`1.12.12.12` / `223.5.5.5`）仅解析节点域名与大陆域名；内网域名走系统/本地 DNS；启用 IPv4 FakeIP（`198.18.0.0/15`）并拦截 DNS `AAAA`。

## 快速使用

### 配合 Argo-Hub (AGH)

在 AGH 管理面板 **Config → 订阅转换配置（`SUB_CONVERTER_CONFIG`）** 中填入：

```text
https://raw.githubusercontent.com/Fiatnorm/AGH-Config/main/mihomo.ini
```

国内拉取 GitHub 较慢时可替换为：

```text
https://testingcf.jsdelivr.net/gh/Fiatnorm/AGH-Config@main/mihomo.ini
```

### 独立使用 Subconverter

```text
https://api.v1.mk/sub?target=clash&url=<URL_ENCODED_SUB_URL>&config=https://raw.githubusercontent.com/Fiatnorm/AGH-Config/main/mihomo.ini&emoji=true&list=false
```

> `.ini` 仅控制策略组与规则；不经由 AGH 时，请通过客户端 Override / Merge 合入 `mihomo.yaml` 中的 `dns`、`sniffer`、`tun` 段落以启用完整防 DNS 泄露。

### 使用 Mihomo 模板

1. 在 [mihomo.yaml](mihomo.yaml) 的 `proxies:` 中填入节点，或取消注释 `proxy-providers:` 并填入订阅链接。
2. 默认仅开启本地混合代理 `7890`（`allow-lan: false`、`tun.enable: false`、`secret: ""`）。如需全局接管可开启 `tun.enable: true`；将控制端口暴露到非本机地址前请先设置强密码 `secret`。
3. 校验配置：

   ```bash
   mihomo -t -f mihomo.yaml
   ```

### 使用 sing-box 模板

1. 将 [singbox.json](singbox.json) 中的示例节点 `Node-Example` 替换为你的节点，并同步填入 `Proxy.outbounds`（保持 `"Auto"` 在第一位）与 `Auto.outbounds`。
2. 路由器或手机等轻量设备可将 `adblocksingbox.srs` 替换为 `https://testingcf.jsdelivr.net/gh/217heidai/adblockfilters@dist/adblocksingboxlite.srs`。
3. 校验配置：

   ```bash
   sing-box check -c singbox.json
   ```

## 节点替换示例

### Mihomo

`Proxy` 与 `Auto` 已启用 `include-all: true`，在 `proxies:` 下填入节点即可自动加入策略组：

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

### sing-box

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

## 项目结构

| 文件 | 内容 |
| --- | --- |
| [mihomo.ini](mihomo.ini) | Subconverter 远程订阅配置 |
| [mihomo.yaml](mihomo.yaml) | Mihomo 基础模板 |
| [singbox.json](singbox.json) | sing-box 1.12+ 基础模板 |
| [LICENSE](LICENSE) | GNU GPL v3.0 协议 |
| [AGENTS.md](AGENTS.md) | 维护与规范约定 |

## 规则来源

所有规则与 GeoData 默认经 `testingcf.jsdelivr.net` 分发：

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：`category-anticensorship`、`google`、`private`、`connectivity-check`、`cn`、`geolocation-cn`、`geoip-cn` 与 GeoData
- [217heidai/adblockfilters](https://github.com/217heidai/adblockfilters)：`adblockloonlite.list`、`adblockmihomolite.mrs`、`adblocksingbox.srs`
- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)：`ChinaDomain.list`、`ChinaCompanyIp.list`

## 问题反馈

提交问题时请附上客户端/内核版本、模板文件名与复现步骤，**务必移除真实节点、密码、UUID 与订阅链接**。[GitHub Issues](https://github.com/Fiatnorm/AGH-Config/issues)

## 许可证

项目以 [GNU General Public License v3.0](LICENSE) 发布，与 [Argo-Hub (AGH)](https://github.com/Fiatnorm/Argo-Hub) 保持一致。

## 致谢

- 感谢 [Argo-Hub](https://github.com/Fiatnorm/Argo-Hub)、[Argo-Singbox](https://github.com/Fiatnorm/Argo-Singbox) 与 [Argo-Xray](https://github.com/Fiatnorm/Argo-Xray) 提供配套订阅与节点体系。
- 感谢 **不良林** 开源的 [nodnsleak.ini](https://github.com/bulianglin/demo/blob/main/nodnsleak.ini)，以及 **Throne** 与 **v2rayN** 提供防 DNS 泄露与 Bypass China 思路参考。
- 感谢 **肥羊** 提供的 [sub-web-modify](https://github.com/youshandefeiyang/sub-web-modify) 与公共订阅转换后端。
- 感谢 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)、[217heidai/adblockfilters](https://github.com/217heidai/adblockfilters) 与 [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 维护开源规则集。

## 免责声明

本项目仅供非营利的学习与技术交流使用，仅提供通用配置模板，不包含任何节点或网络服务。使用本项目须遵守所在地适用法律法规，作者不对使用者的不当行为及其后果承担责任。
