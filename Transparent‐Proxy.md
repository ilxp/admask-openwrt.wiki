# 🌐 透明代理与网络配置

AdMask 在 OpenWrt 上的透明代理依赖于 `TPROXY` 和 `nftables`。

## 🚀 基础运行
正常情况下，安装 `.ipk` 后会自动配置好 IP 规则、路由表以及 nftables 规则，并接管局域网的 `80` 和 `443` 端口。你无需手动干预。

## 🛡️ 配合 Clash / PassWall 翻墙（高级）

如果你家里有软路由，并且想实现 **“先由 AdMask 去广告，再交给 Clash 科学上网”** 的终极链路：

1. **关闭 Clash 的透明代理**（或者确保其不占用 80/443 端口）。
2. 确保 Clash 的 HTTP 代理端口（通常是 `7890`）处于开启状态。
3. 修改 AdMask 的启动参数（在 `/etc/config/admask` 中），添加上游代理：
   ```bash
   uci set admask.@admask[0].upstream_proxy='http://127.0.0.1:7890'
   uci commit admask
   /etc/init.d/admask restart
   ```
4. **原理**：局域网的流量 ➡️ AdMask（解密去广告）➡️ 转发给 Clash（翻墙）➡️ 目标网站。
   *不用担心内网 NAS 或路由器后台打不开，AdMask 会自动识别内网并跳过代理。*