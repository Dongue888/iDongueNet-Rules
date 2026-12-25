# iDongueNet Rules

公共规则清单，采用 Surge / Mihomo (`classical` + `text`) 通用文本格式。每行只写匹配条件，具体出口策略由客户端配置决定。

| 建议顺序 | 规则清单 | 用途说明 | 推荐策略 |
| --- | --- | --- | --- |
| 1 | [Reject.list](Rule/Reject.list) | 广告与隐私追踪拦截 | `REJECT` |
| 2 | [Apple.list](Rule/Apple.list) | Apple 系统、iCloud、App Store 及 APNs 推送（含 `17.0.0.0/8`） | `Daily` |
| 3 | [Bank-GB.list](Rule/Bank-GB.list) | 英国银行、支付及金融服务（Lloyds / Monzo / Zopa / TransferGo / Coinbase / LemFi / Yonder / PayPal 等） | `Bank-GB` |
| 4 | [Bank-DE.list](Rule/Bank-DE.list) | 德国银行及金融服务（Bunq / N26 / VIMpay / Satispay / XTB 等） | `Bank-DE` |
| 5 | [AI.list](Rule/AI.list) | ChatGPT / Claude / Gemini / Muse AI / Antigravity / Grok 等 AI 服务 | `AI` |
| 6 | [Daily.list](Rule/Daily.list) | 搜索、视频、社交、开发及 Telegram（含官方 IP 段） | `Daily` |
| 7 | [Direct.list](Rule/Direct.list) | 国内高频站点及 Wise / Outlook / Steam 等明确直连服务 | `DIRECT` |

> 建议在客户端规则顶部保留局域网直连（`RULE-SET,LAN,DIRECT`）与 `DOMAIN,captive.apple.com,DIRECT`（防止公共 Wi-Fi 认证页受阻），并在 `Daily.list` 后按需补充 `DOMAIN-SUFFIX,co.uk,Bank-GB`、`GEOIP,CN,DIRECT` 与 `FINAL,Daily`。

## 接入示例

### Surge

```ini
RULE-SET,https://raw.githubusercontent.com/Dongue888/iDongueNet-Rules/main/Rule/Apple.list,Daily
```

### Clash / Mihomo

```yaml
rule-providers:
  apple:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/Dongue888/iDongueNet-Rules/main/Rule/Apple.list"
    path: ./ruleset/apple.list
    interval: 86400
```
