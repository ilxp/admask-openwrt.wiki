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

## 3. 下载 CA 证书
* 安装完成后，刷新 LuCI 页面。
* 在顶部菜单栏找到 **服务 (Services) -> AdMask**。
* **⭐ 第一步：下载证书**。在概览页面（或证书页面），点击 **下载 CA 证书 (Download CA Certificate)**，将 `ca.crt` 文件保存到你的电脑上（稍后要在手机和电脑上安装，这是上网的前提）。

## 4. ⭐ 添加需要接管的设备 (MAC 地址)
这是透明代理最关键的一步。AdMask 需要知道局域网中**哪些设备**的流量需要被解密过滤。
* 在 AdMask 的 LuCI 界面中，找到 **设备管理 (Device Management)** 或 **生效设备 (Target Devices)** 选项卡。
* **添加设备**：输入你手机、电脑或电视的 **MAC 地址**（例如 `AA:BB:CC:DD:EE:FF`）。
* **保存并应用**。
> 💡 **说明**：
> * 如果填入 MAC 地址，AdMask 会生成对应的 `nftables` 规则，**只接管这些设备的 80/443 端口流量**。
> * 如果你希望接管**全屋所有设备**，可以在设置里选择“接管全部局域网设备”（或留空 MAC 列表，具体取决于固件版本）。
> * **强烈建议**：不要把家里的智能家居（如扫地机器人、智能插座）加入列表，防止它们因证书校验失败而离线。

## 5. 启动服务
* 回到 AdMask 概览页面。
* 点击页面下方的 **启用 (Enable)** 或 **启动 (Start)** 按钮，服务即可运行。
* 此时，你添加到列表中的设备，只要装好了 CA 证书，就能享受无广告的网络了。