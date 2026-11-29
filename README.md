# 远协 · 客户端下载

**当前版本：0.20.17** · [查看最新发布说明与全部附件](https://github.com/youdaoSu/yuanxie-releases/releases/latest)

正式入口：[yuanxie.hengyuan.team](https://yuanxie.hengyuan.team)。新版客户端默认连接此入口，并验证服务器签名。旧客户端如仍连接旧 Pages 地址，请先下载新版；用户主动填写的自定义服务器设置会保留。

| 电脑 | 安装包 | 安装方式 |
| --- | --- | --- |
| Windows x64（Intel / AMD） | [Windows 0.20.17 EXE 安装包](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-0.20.17-Windows-x64.exe) | 双击安装；再次运行新版安装包可覆盖升级；系统「已安装的应用」中卸载 |
| Mac Apple Silicon（M 系列） | [macOS 0.20.17 ARM64 PKG 安装包](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-0.20.17-macOS-arm64.pkg) · [DMG](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-Desktop-0.20.17-macOS-arm64.dmg) | PKG 安装到「应用程序／远协.app」，新版可覆盖升级；退出应用后移至废纸篓卸载 |
| Ubuntu / Debian x64（暂停更新） | [Linux 0.20.2 x64 DEB](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.2/YuanXie-Desktop-0.20.2-Linux-x64.deb) | 使用系统软件安装器；其他附件见 0.20.2 发布页 |

每份安装包提供同名 SHA-256 校验文件。Windows 安装和卸载仅处理程序文件，保留用户设置。Mac PKG 尚无 Apple Installer 签名，应用沿用开发签名，尚未通过 Apple 公证。Linux 在软件管理器安装、更新和卸载。内部兼容更新仍保留 ZIP 与更新块清单，不作为默认人工安装方式。当前不提供 Intel Mac、Linux ARM64 安装包。

校验文件：[Windows EXE SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-0.20.17-Windows-x64.exe.sha256) · [Mac PKG SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-0.20.17-macOS-arm64.pkg.sha256) · [Mac DMG SHA-256](https://github.com/youdaoSu/yuanxie-releases/releases/download/v0.20.17/YuanXie-Desktop-0.20.17-macOS-arm64.dmg.sha256)。

## 本版功能与限制

| 功能 | 当前情况 |
| --- | --- |
| 共享面板、文字协作 | 创建时设定开放时间与有效期，支持预约。普通用户可创建 15 分钟试用面板。软件内通过固定 12 位房间号加入。面板到期或创建者结束后回收房间号。管理员可选择托管后离开，成员继续协作。历史面板仅保存在本机。可直接粘贴截图、网页图标和含箭头的步骤。常用编辑操作可在「更多 → 编辑工具栏」中添加或移除。粘贴回答时保留段落、标题和加粗，可切换 Markdown 原文。 |
| 面板布局 | 成员权限按钮、语音操作和设置会随内容换行。模板与长说明可展开，版本历史保留代码的行和缩进。 |
| 桌面外观 | 主窗口、会议和语音问答的标题栏跟随界面的明暗和主题色，也支持跟随系统。 |
| 套餐与激活码 | 统一展示套餐额度、单次共享时长和默认有效期。生成激活码可沿用套餐设置，或为本批指定精确到分钟的截止时间。到期后仍可登录，系统会恢复之前仍有效的套餐身份。 |
| 会议与共享 | Windows 会议可铺满当前显示器。成员列表集中显示设备请求，会议可分别恢复麦克风和共享声音。提供麦克风、摄像头、屏幕共享及共享声音；由操作系统权限、设备及所选音源支持情况决定是否可用 |
| 设备请求与远程协助 | 共享整个屏幕时，由共享者授权指定协助人，也可选择信任至面板销毁。再次共享时可主动恢复协助，本机可随时停止或撤销授权 |
| 个人语音助手 | 可转写自己的麦克风或本机声音。模型自动优先参考飞书面经，库里缺少相关记录时直接作答。成员开启麦克风或共享电脑声音时，可同时允许主持人转写这路声音，也可随时撤回。说完一题点「问题已说完」生成回答，再点这道题的「发布答案」，将回答正文写入所选面板文件。问答支持 Markdown 显示和复制，在面板结束前可重新打开查看。 |
| 本场简历与岗位 JD | 每位成员可填写临时材料或导入 PDF／DOCX／ODT／TXT／MD，单份上限 20 MiB；使用他人材料须来源本人确认，修改后需重新同意，可撤回 |
| 文字记录与复盘 | 管理员可从管理后台直接打开飞书「面试记录」表。可导出 Word 面经、复盘，并按管理员配置保存到飞书；原始转写及 AI 内容需要人工核对，不保证识别和回答完全正确 |
| 会议录制 | 可录制会议画面，也可选择整个屏幕或指定窗口。录制前选择可用音源，完成后保存到本机。 |
| 窗口捕获保护 | 取决于系统及捕获方式，不保证所有录屏中均排除窗口或无黑框；Linux 不支持防录屏 |

语音服务与回答在共享面板顶部「语音问答」统一设置和查看。成员可使用自己的有效模型凭据，也可由创建者明确授权共用本场服务；调用费用计入所选服务账号。临时简历和 JD 不自动保存为长期个人档案；分享回答前请核对其中的个人信息。

## Mac 安装说明

当前 Mac 包使用开发签名，**尚未经过 Apple Developer ID 签名与公证**。系统可能要求手动确认打开，以及重新确认录屏、系统声音、麦克风、摄像头或辅助功能权限。请只针对本应用按系统提示处理，不关闭全局安全检查。新旧签名应用之间不保证自动继承权限。

GitHub 下载受所在网络影响；能够打开官网不表示所有网络均能直接下载 GitHub 附件。

## Linux 维护安排

Linux 桌面保留 0.20.2 下载，暂不继续更新；Windows、macOS 与网页／云端继续维护。保留版如仍连接旧 Pages 地址，请在服务器设置中手动填写 `https://yuanxie.hengyuan.team`，也可使用网页版。Linux 默认快捷键为主窗口 Ctrl＋Shift＋F12、透明 Ctrl＋Shift＋F11、会议 Ctrl＋Shift＋F10、问答 Ctrl＋Shift＋F9，可在设置中调整。全局快捷键是否可用取决于桌面环境。

此仓库仅分发安装包、校验文件和说明，应用源码保持私有。历史安装包的旧服务器不作为推荐入口。
