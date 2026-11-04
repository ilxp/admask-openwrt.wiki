# 🔧 常见问题排查 (FAQ)

### ❌ 启动失败 / 日志提示 `load rules config: source "xxx": type is required`
**原因**：你的订阅配置文件格式有误。
**解决**：检查 `/etc/admask/rules-sources.yaml`，确保每个源都有 `type: remote` 这一行，且 `refresh` 格式为 `24h` 而不是纯数字。

### ⚠️ 网页打不开 / 提示证书风险
**原因**：设备没有正确安装并信任 AdMask 的 CA 证书。
**解决**：重新按照 [安装 CA 证书](Install-CA-Certificate) 安装证书，务必检查是否在系统里开启了“信任”开关。

### 🐢 视频加载速度变慢
**原因**：CDN 分片被 AdMask 接管（MITM），导致并发受限。
**解决**：确保 `video-cdn-passthrough` 功能开启（默认是开启的）。你可以检查配置或日志，确保主流视频网站的 CDN 域名被加入了直通白名单。

### 🚫 某视频网站提示“请关闭 VPN 或代理软件”
**原因**：该网站有反广告检测，或者强制使用 Widevine DRM。
**解决**：这是物理极限。你需要把该网站的主域名加入 `video-cdn-passthrough.yaml` 白名单，放弃对该站的广告拦截以换取正常播放。

### 📉 内存占用太高（小内存路由器）
**解决**：在 `rules-sources.yaml` 的 `options` 中，限制 `max_generic_css_kb: 1500`，或者关闭副引擎（启动参数加 `-adblock-engine none`），并清理无用的订阅源。