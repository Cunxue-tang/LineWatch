# LineWatch · 线路助手

配合本机 Clash Verge Rev，分开查看 AI 和海外网页的连接状态。首次启动只检测。可按组选择备用节点，再根据测试结果决定是否开启自动切换。使用原版可直接下载成品。想按自己的习惯改功能，可下载可修改版或源代码。

| 平台 | 下载 | 运行条件 |
| --- | --- | --- |
| Mac | [下载 Apple 芯片版](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-macOS-arm64.zip) | macOS 14 或更高版本，Apple 芯片 |
| Windows | [下载 Windows 预览版](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-Windows.zip) | Windows 10 / 11，.NET Framework 4.8 |

## 想交给 Codex 修改

[Windows 程序和源码一起下载](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-Windows-Editable-2.2.1.zip)　·　[单独下载 Mac 和 Windows 源码](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-Source-2.2.1.zip)

Windows 可修改版和原版二选一即可。可修改版解压后有两个文件夹。

- `App` 内的 `LineWatchCustom.exe` 是 Windows 预览版。把整个 App 文件夹放在固定位置，首次使用不需要编译。需 .NET Framework 4.8，程序未签名。运行前请核对来源，遵守系统安全提示。
- `LineWatch-Custom` 里有完整工程、README.md 和 AGENTS.md。用 Codex 打开这个文件夹，告诉它想改什么，以后继续使用同一份工程。Windows 编译用 .NET 8 SDK，Mac 使用 Swift 与系统构建工具。

可修改版使用独立设置，不继承原版的授权。两者连接同一台电脑上的 Clash 时，请只让一个版本自动管理同一分组。Windows 版已交叉编译并通过 26 项模拟检查，仍需在 Windows 真机验证。Mac 工程通过本机编译、150 项断言和隔离接口测试。

### 给 Windows Codex 的一段话

> 请下载 https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-Windows-Editable-2.2.1.zip 并核对下方的 ZIP 校验值。在当前用户目录独立安装 App 文件夹，给 LineWatchCustom.exe 建立桌面快捷方式，将 LineWatch-Custom 源码保存在文档里。保留已有项目和配置。按系统安全提示启动程序，先只读检查 Clash Verge Rev 的 AI 和网页组。以后就在这个工程里按我的要求改，保留回退版本，测试后编译。

## 第一次使用原版

1. 先启动本机 Clash Verge Rev 和内核。程序不提供订阅或节点，不需要提供账号或把订阅交给他人。
2. 解压后将 Mac 应用移入「应用程序」，Windows 版放在固定的个人文件夹里运行 LineWatch.exe。无需管理员权限。Mac 为本机签名、未经 Apple 公证，Windows 未签名。请先核对来源与校验值，遵守系统安全提示。
3. 先用「只读对比」查看连接。AI 和网页应分配给两个不同的手动选择组，每组选择一个具体节点和 1 至 5 个备用。开启换线需要逐组确认。Windows 预览版通过本机命名管道对接，已交叉编译和模拟测试，尚未在 Windows 实机验收。
4. 自动切换开启后可能改变出口地区或引发重连。程序会复测异常，并检查负载、任务与线路身份。任务识别存在局限，重要工作期间可开启一小时保护。到点测速可能因保护而跳过。
5. 关闭主窗口后继续在 Mac 菜单栏或 Windows 托盘运行，右键可退出。登录自启可选，开启后在后台启动。移走应用前请先关闭自启。

## 2.2.1 校验值

使用 SHA-256 核对下载的 ZIP 文件。

- Mac — `009d5e97e66c78e729addc545054a278aa8cc5d8b26c86a0ca9f113cdc5b0ad7`
- Windows — `d247bba02ce63133cec414eb6efa90e394d391319637d644a0b71f2ef9af8f1f`
- Windows 程序和源码 — `1b52987dd1cfe74151649ab35e0d1bfdb1459fc7cfc365544b4b3c2cce52794e`
- 双平台源码 — `f194903608f54363ed81ae55189f19c4901b34e248d20c729d549cb8af81800c`

程序在本机保存偏好与检测记录。检测会访问公开测试地址，下载样本为国内和代理入口各 1 MiB。无需保持 Codex 会话打开。
