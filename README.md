# 远协 · 客户端下载

**当前版本：0.20.18** · [查看最新发布说明与全部附件](https://github.com/youdaoSu/yuanxie-releases/releases/latest)

正式入口：[yuanxie.hengyuan.team](https://yuanxie.hengyuan.team)。新版客户端默认连接此入口，并验证服务器签名。旧客户端如仍连接旧 Pages 地址，请先下载新版；用户主动填写的自定义服务器设置会保留。

| 电脑 | 安装包 | 安装方式 |
| --- | --- | --- |
| Windows x64（Intel / AMD） | [Windows 0.20.18 EXE 安装包](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-0.20.18-Windows-x64.exe) | 双击安装；再次运行新版安装包可覆盖升级；系统「已安装的应用」中卸载 |
| Mac Apple Silicon（M 系列） | [macOS 0.20.18 ARM64 PKG 安装包](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-0.20.18-macOS-arm64.pkg) · [DMG](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-Desktop-0.20.18-macOS-arm64.dmg) | PKG 安装到「应用程序／远协.app」，新版可覆盖升级；退出应用后移至废纸篓卸载 |
| Mac Intel（macOS 13 及以上） | [官网直连下载 Intel PKG](https://yuanxie.hengyuan.team/downloads/YuanXie-0.20.18-macOS-x64.pkg) · [国内加速下载](https://cnb.cool/hengyuan-yuanxie/yuanxie-releases/-/releases/download/v0.20.18/YuanXie-0.20.18-macOS-x64.pkg) | 打开安装包，安装到「应用程序／远协.app」。 |
| Ubuntu / Debian x64（暂停更新） | [Linux 0.20.2 x64 DEB](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.2/YuanXie-Desktop-0.20.2-Linux-x64.deb) | 使用系统软件安装器；其他附件见 0.20.2 发布页 |

每份安装包提供同名 SHA-256 校验文件。Windows 安装和卸载仅处理程序文件，保留用户设置。Mac PKG 尚无 Apple Installer 签名，应用沿用开发签名，尚未通过 Apple 公证。Linux 在软件管理器安装、更新和卸载。内部兼容更新仍保留 ZIP 与更新块清单，不作为默认人工安装方式。Linux ARM64 安装包暂未提供。

校验文件：[Windows EXE SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-0.20.18-Windows-x64.exe.sha256) · [Mac PKG SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-0.20.18-macOS-arm64.pkg.sha256) · [Intel Mac PKG SHA-256](https://yuanxie.hengyuan.team/downloads/YuanXie-0.20.18-macOS-x64.pkg.sha256) · [Mac DMG SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.18/YuanXie-Desktop-0.20.18-macOS-arm64.dmg.sha256)。

## 远协可以做什么

- **共享面板**　用房间号邀请成员，一起编辑文字、代码和图片。
- **会议协作**　在面板内通话、共享屏幕或录制会议。需要远程协助时，由共享者授权，随时可以停止。
- **语音问答**　把语音转成文字，生成参考回答，核对后可写入指定面板文件或导出复盘。转写他人声音须经本人同意。

## Mac 安装说明

当前 Mac 包使用开发签名，**尚未经过 Apple Developer ID 签名与公证**。系统可能要求手动确认打开，以及重新确认录屏、系统声音、麦克风、摄像头或辅助功能权限。请只针对本应用按系统提示处理，不关闭全局安全检查。新旧签名应用之间不保证自动继承权限。

GitHub 下载受所在网络影响；能够打开官网不表示所有网络均能直接下载 GitHub 附件。

## Linux 维护安排

Linux 桌面保留 0.20.2 下载，暂不继续更新；Windows、macOS 与网页／云端继续维护。保留版如仍连接旧 Pages 地址，请在服务器设置中手动填写 `https://yuanxie.hengyuan.team`，也可使用网页版。Linux 默认快捷键为主窗口 Ctrl＋Shift＋F12、透明 Ctrl＋Shift＋F11、会议 Ctrl＋Shift＋F10、问答 Ctrl＋Shift＋F9，可在设置中调整。全局快捷键是否可用取决于桌面环境。

此仓库仅分发安装包、校验文件和说明，应用源码保持私有。历史安装包的旧服务器不作为推荐入口。
