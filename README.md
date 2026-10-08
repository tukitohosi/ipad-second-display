# iPad互联

简体中文 | [English](README.en.md)

**通过 USB 或 Wi-Fi，把 iPad 变成 Windows 副屏。**

在 iPad 上继续使用 Windows 的桌面、任务栏和应用窗口，并通过触摸、滚动或 Apple Pencil 操作电脑。

当前版本为 **0.3.0-preview**。[下载](https://github.com/tukitohosi/ipad-second-display/releases/tag/v0.3.0-preview) · [使用说明](docs/使用说明.md)

## 主要功能

- 原生 Windows 扩展桌面，可在显示设置中调整排列和缩放。
- USB 与 Wi-Fi 连接、自动发现、手动地址和画质预设。
- 通过稳定设备 ID 识别 iPad，并在已配置的设备之间按优先级选择连接。
- 网络地址变化时，结合 Bonjour 与当前网络内已确认的 MAC 记录寻找设备。
- 断线重连、设备切换、系统托盘和脱敏诊断导出。

## 下载与准备

从 [发布页](https://github.com/tukitohosi/ipad-second-display/releases/tag/v0.3.0-preview) 下载：

- iPadSecondDisplay-0.3.0-preview-Setup-x64.exe：Windows x64 安装版。
- iPadSecondDisplay-0.3.0-preview-portable.exe：便携程序。
- iPadSecondDisplay-source-0.3.0-preview.zip：对应源码。

Windows 需要可用的 Parsec Virtual Display Driver；iPad 需要 [OpenDisplay](https://github.com/peetzweg/opendisplay) 接收端。驱动单独安装，USB 连接还需要 Apple 设备服务。校验值见同页的 SHA256SUMS-0.3.0-preview.txt。

驱动安装、共存与移除步骤见 [驱动说明](docs/驱动安全与回滚.md)。应用安装器不安装或卸载第三方驱动。

## 开始使用

1. 在 iPad 前台打开 OpenDisplay。
2. 打开 iPad互联，在设备列表选择 iPad，或插入 USB 数据线。
3. 点击“自动连接”或“连接所选”。
4. 在 Windows 显示设置中调整副屏位置和缩放。

关闭主窗口会收起到托盘，选择托盘“退出”结束运行。详细操作见 [使用说明](docs/使用说明.md)。

## 当前限制

- 同一时间连接并传流一台 iPad，可配置其他设备作为备用。
- 接收端需要保持前台；无线连接仅用于可信私有局域网，OpenDisplay v3 的 TCP 协议没有加密和认证。
- 不支持音频、剪贴板共享或控制 iPad 原生应用。
- 画面通过 H.264 压缩传输，不提供无损画面或完整 HDR 支持。
- 使用第三方 Parsec 驱动接口，不属于 Parsec 官方集成。

## 从源码构建

需要 Visual Studio C++ 构建工具、Windows SDK 和 CMake 3.25 或更新版本。

~~~powershell
cmake --preset vs2022-x64
cmake --build --preset release
~~~

本项目基于 [OpenDisplay Windows sender](https://github.com/martinhoess/opendisplay-win)，遵循 [GPL-3.0-or-later](LICENSE)。第三方组件见 [声明文件](THIRD_PARTY_NOTICES.txt)。
