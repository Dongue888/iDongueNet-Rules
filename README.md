# iDongueNet Rules

公共域名匹配清单，采用 Surge 规则集文本格式。每行只写匹配条件，具体出口由使用方决定。Mihomo 可按 classical、text 类型加载。

| 分类 | 内容 |
| --- | --- |
| [英国服务](Rule/Bank-GB.list) | 英国相关金融、支付与其他服务 |
| [德国服务](Rule/Bank-DE.list) | 德国相关金融与支付服务 |
| [拦截](Rule/Reject.list) | 广告域名与关键字，使用前请检查误拦截风险 |
| [直连](Rule/Direct.list) | Apple 等常用服务 |
| [AI](Rule/AI.list) | ChatGPT、Claude、Gemini、Grok 等模型和开发工具 |
| [日常](Rule/Daily.list) | 搜索、视频、社交和开发服务 |
| 默认 | 在客户端用 FINAL 或 MATCH 设置 |

## 接入

以英国服务清单为例，将 Bank-GB 换成自己的策略名。

```ini
RULE-SET,https://raw.githubusercontent.com/Dongue888/iDongueNet-Rules/main/Rule/Bank-GB.list,Bank-GB
```

AI 规则应放在日常规则前，以免 Google 等通用域名先匹配。英国的 co.uk 兜底应放在具体的 Google、YouTube 和 Apple 规则之后。

这些列表只覆盖公共域名，不能保证某个应用的所有请求都命中。更精确的内容商店例外应排在 Apple 域名之前。UDP 限制、局域网、地区路由和兜底由客户端配置。需要固定版本时可将 main 替换为审核过的提交号。
