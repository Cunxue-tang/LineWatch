# LineWatch · 线路助手

配合本机 Clash Verge Rev，分开查看 AI 和海外网页的连接状态。首次启动只检测。可按组选择备用节点，再根据测试结果决定是否开启自动切换。此仓库只发布打包应用和使用说明。

| 平台 | 下载 | 运行条件 |
| --- | --- | --- |
| Mac | [下载 Apple 芯片版](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-macOS-arm64.zip) | macOS 14 或更高版本，Apple 芯片 |
| Windows | [下载 Windows 预览版](https://github.com/Cunxue-tang/LineWatch/raw/refs/heads/main/LineWatch-Windows.zip) | Windows 10 / 11，.NET Framework 4.8 |

## 第一次使用

1. 先启动本机 Clash Verge Rev 和内核。程序不提供订阅或节点，不需要提供账号或把订阅交给他人。
2. 解压后将 Mac 应用移入「应用程序」，Windows 版放在固定的个人文件夹里运行 LineWatch.exe。无需管理员权限。Mac 为本机签名、未经 Apple 公证，Windows 未签名。请先核对来源与校验值，遵守系统安全提示。
3. 先用「只读对比」查看连接。AI 和网页应分配给两个不同的手动选择组，每组选择一个具体节点和 1 至 5 个备用。开启换线需要逐组确认。Windows 预览版通过本机命名管道对接，已交叉编译和模拟测试，尚未在 Windows 实机验收。
4. 自动切换开启后可能改变出口地区或引发重连。程序会复测异常，并检查负载、任务与线路身份。任务识别存在局限，重要工作期间可开启一小时保护。到点测速可能因保护而跳过。
5. 关闭主窗口后继续在 Mac 菜单栏或 Windows 托盘运行，右键可退出。登录自启可选，开启后在后台启动。移走应用前请先关闭自启。

## 2.2.1 校验值

使用 SHA-256 核对下载的 ZIP 文件。

- Mac — `009d5e97e66c78e729addc545054a278aa8cc5d8b26c86a0ca9f113cdc5b0ad7`
- Windows — `d247bba02ce63133cec414eb6efa90e394d391319637d644a0b71f2ef9af8f1f`

程序在本机保存偏好与检测记录。检测会访问公开测试地址，下载样本为国内和代理入口各 1 MiB。无需保持 Codex 会话打开。
