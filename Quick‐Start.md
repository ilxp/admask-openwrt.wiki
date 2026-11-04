# 🚀 快速安装指南

## 🐧 OpenWrt 路由器（推荐）

AdMask 为 OpenWrt 提供了预编译的 `.ipk` 安装包。
1. 前往 [Releases](https://github.com/ilxp/admask/releases) 页面。
2. **确认你的路由器架构**（通常是 `aarch64`、`mipsel` 或 `x86_64`）。
3. 下载对应的 `AdMask-<架构>-openwrt-xx.xx.tar.gz` 或 `.ipk`。
4. 通过路由器后台的「软件包」或 SSH 上传安装：
   ```bash
   opkg install ./AdMask-xxx.ipk
   ```
5. 安装完成后，服务会自动启动。可以通过 `/etc/init.d/admask status` 查看状态。

## 🪟 Windows / 🍎 macOS / 通用 Linux

1. 下载对应系统的压缩包（例如 `admask-windows-amd64.zip`）。
2. 解压到任意目录（例如 `D:\admask\`）。
3. 打开命令行（CMD/PowerShell），运行：
   ```cmd
   admask.exe -addr 0.0.0.0:18080 -v
   ```
4. 程序会提示你 CA 证书的生成路径（默认在 `./config/certs/ca.crt`）。
5. 将浏览器的 HTTP 代理指向 `127.0.0.1:18080` 即可。