# Clash / Mihomo 自定义分流规则

本仓库仅存放分流规则（不包含任何代理节点与密钥信息），供 ClashMac / Mihomo 通过 `rule-providers` 远程订阅使用。

## 规则文件说明

- `rules/direct.yaml`：微信 / 腾讯系及自定义直连规则
- `rules/ai.yaml`：Claude / Claude Code、OpenAI / ChatGPT、Google Gemini / AI Studio、GitHub & Microsoft Copilot、Cursor 等 AI 服务规则
- `rules/proxy.yaml`：自定义海外代理域名（开发者站点及日常补充）

## 新增规则方式

所有文件均为 Mihomo `classical` 格式，直接往 `payload:` 下追加即可（不需要在末尾写策略组名），例如：

```yaml
payload:
  - DOMAIN-SUFFIX,example.com
  - DOMAIN-KEYWORD,keyword
  - PROCESS-NAME,AppName
```

推送到 `main` 分支后，ClashMac 会按 `interval` 自动更新，或在界面中手动刷新规则集立即生效。

## Shadowrocket（小火箭）使用

`shadowrocket/` 目录提供了兼容 Shadowrocket / Surge 的 `.list` 规则和纯分流配置（不含任何节点信息）：

- 配置订阅链接（在 Shadowrocket →「配置」→ 右上角 `+` → 粘贴 URL 下载并启用）：
  `https://raw.githubusercontent.com/KmiaoXuan/clash-rules/main/shadowrocket/panstar-rules.conf`
- 对应规则集：
  - `shadowrocket/direct.list`：微信 / 腾讯及自定义直连规则
  - `shadowrocket/ai.list`：AI 模型与编程助手规则
  - `shadowrocket/proxy.list`：自定义海外代理规则

使用步骤：导入自己的节点后，在首页将「全局路由」设置为 **配置（Config）** 即可。
