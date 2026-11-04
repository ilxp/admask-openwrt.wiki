# 🚀 OpenWrt 安装与初始化

## 1. 确认路由器架构
在下载安装包前，你需要知道路由器的 CPU 架构。
* 登录路由器 LuCI 后台，点击 **状态 (Status) -> 概览 (Overview)**。
* 找到 **架构 (Architecture)** 或 **Target Platform**（例如 `aarch64_cortex-a53`、`x86_64`、`mipsel_24kc`）。
* 去 [Releases](https://github.com/ilxp/admask/releases) 页面下载对应架构的 `AdMask-xxx-openwrt-xx.xx.tar.gz` 或 `.ipk` 安装包。

## 2. 安装 IPK
* 进入 LuCI 后台 -> **系统 (System) -> 软件包 (Software)**。
* 点击 **上传软件包 (Upload Package)**，选择刚刚下载的 `.ipk` 文件。
* 点击 **安装 (Install)**，等待安装完成。

## 3. 进入 AdMask 界面并下载证书
* 安装完成后，刷新 LuCI 页面。
* 在顶部菜单栏找到 **服务 (Services) -> AdMask**。
* **⭐ 第一步：下载证书**。在概览页面（或证书页面），点击 **下载 CA 证书 (Download CA Certificate)**，将 `ca.crt` 文件保存到你的电脑上（稍后要在手机和电脑上安装，这是上网的前提）。
* 点击页面下方的 **启用 (Enable)** 或 **启动 (Start)** 按钮，服务即可运行。

> **⚠️ 提示**：默认情况下，AdMask 开启后会自动接管局域网的 80 和 443 端口（透明代理），你不需要在客户端配置任何代理地址，只需安装证书即可。