# 📑 配置规则与订阅

## 📄 订阅源配置 (`rules-sources.yaml`)

AdMask 支持使用在线订阅（如 AdGuard、EasyList）或本地规则。由于它运行在局域网，你需要正确配置 `rules-sources.yaml`（在 OpenWrt 上通常由 UCI 生成）。

一个**标准且正确**的订阅配置如下：

```yaml
sources:
  - name: AdGuard Chinese
    type: remote  # ⚠️ 必填项！可选值：remote (在线) 或 file (本地)
    url: https://filters.adtidy.org/extension/ublock/filters/224.txt
    refresh: 24h  # ⚠️ 必须是带单位的字符串（如 24h），不能只写 24
    enabled: true
```

> **⚠️ 避坑指南**：
> 如果配置中缺少 `type` 字段，或者 `refresh` 填了纯数字，AdMask 会在启动时报错 `load rules config failed` 并**直接退出**。请务必检查 YAML 格式！

## 📁 本地规则目录 (`rules.d/`)

你可以在 `/etc/admask/rules.d/` 中放入 `.txt` 格式的规则。
* `10-whitelist.txt`：白名单。格式：`@@||example.com^`（放行）。
* `20-blacklist.txt`：黑名单。格式：`||ads.example.com^`（拦截）。
* `99-custom.txt`：自定义规则。

修改本地规则后，需要重启 AdMask 生效：`/etc/init.d/admask restart`。