# crazy — 个人代理分流规则与图标资产库

供云端托管的 **Surge**、**OpenClash**、**Mihomo / FlClash** 三端配置统一引用的模块化规则集、图标库与辅助脚本。

## 目录结构

| 路径 | 用途 |
|---|---|
| `rules/custom/Direct.list` | 个人国内直连增强规则（银行/金融、全屋智能家居 IoT、电信小翼管家、政务与常用国内大厂，484 条） |
| `rules/custom/Reject.list` | 个人精简广告/追踪拦截补充规则 |
| `rules/custom/PT.list` | 国内可直连 PT 站点与 BT 端口规则（`u2.dmhy.org` 除外，保持走代理） |
| `rules/ai/` | AI 服务分流（`Claude.list`） |
| `rules/apple/` | 苹果专项规则（`TestFlight.list`、`BlockUpdate.list`） |
| `rules/finance/` | 金融与交易所分流（Binance / Bybit / N26 / SafePal / Wise / bet365） |
| `rules/vowifi/` | 多国运营商 VoWiFi 精准出口规则（AU / DE / HK / IS / NL / NZ / TH / UA / UK / US） |
| `icons/` & `crazy_iconset.json` | 策略组统一图标包（63 枚自选 + 355 枚 Qure Color，共 418 枚 PNG） |
| `scripts/` | Surge 排查上报脚本与 Sub-Store 重命名脚本 |

## 维护约定
- 本仓库仅存放可公开的分流规则、图标与无密钥脚本，**严禁提交任何密码、Token、Cookie、私钥或节点订阅链接**。
- `rules/custom/*.list` 同时被 Surge 与 Clash/Mihomo 引用，避免写入 `USER-AGENT` 等 Clash 不支持的规则类型。
