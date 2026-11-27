<p align="center">
  <a href="https://onigio.com"><img src="assets/logo-full.svg" alt="Onigio" height="64"></a>
</p>

<p align="center">
  <b>装在你自己电脑上的 AI Agent。</b><br>
  Windows 与 Linux · 操作电脑（computer use）· Linux 虚拟机 · MCP 与 Skill · 手机远程控制
</p>

<p align="center">
  <a href="https://onigio.com/download">下载</a> ·
  <a href="https://onigio.com">官网</a> ·
  <a href="docs/README.md">文档</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="docs/zh-CN/faq.md">常见问题</a> ·
  <a href="README.md">English</a>
</p>

![Onigio 桌面版](assets/onigio-desktop-poster.jpg)

## Onigio 是什么

Onigio 是一个装在电脑上的 AI Agent。你跟它说要做什么，它自己读写文件、跑命令、操作桌面应用把事情做完。它只碰你允许的文件夹和应用。

同一个账号三处通用：

- **桌面版**：Windows 10/11（x64、ARM64），Linux `.deb`（x64、ARM64）。Agent 在你自己的电脑上跑；Windows 上默认跑在一台 Linux 虚拟机里，它执行的命令都在虚拟机里。
- **网页版**：[onigio.com/ask](https://onigio.com/ask)，对话、搜索，还有跑在云端沙箱里的 Agent 工作台，不用安装。
- **手机浏览器**：电脑上打开远程控制，手机扫码，就能接着指挥电脑上的 Agent。

名字来自日语 onigiri（饭团）。

## 能做什么

| 方面 | 说明 |
| --- | --- |
| 写代码、改文件 | 在工作文件夹里读、改、建文件，跑命令，每一步实时显示。命令和改动可以逐个批准，也可以选「本会话允许」。 |
| [操作电脑](docs/zh-CN/computer-use.md) | 像人一样操作 Windows 应用：在 Excel 里填表、在 PPT 里写标题、在画图里画画。你决定它能碰哪些应用；它操作时屏幕四周亮起光圈；按 `Esc` 立刻收回控制权。 |
| Linux 虚拟机 | Windows 上 Agent 在 Ubuntu 虚拟机里工作，虚拟机内有全部权限，电脑上的磁盘挂在里面。虚拟机就是边界。 |
| [手机远程控制](docs/remote-control.md) | 在手机上给电脑上的 Agent 派任务；任务完成或需要你批准时通知到手机。 |
| [MCP 与 Skill](docs/mcp-and-skills.md) | 一条命令给 Agent 装工具，例如 `onigio install store:mcp/<名字>`，密钥只留在你的电脑上。 |
| [命令行](docs/cli.md) | 桌面版背后的 `onigio` 命令行也能在终端里单独用。 |
| [语音对话](docs/zh-CN/voice.md) | 不用打字直接说：一直在听、出声回答、随时插话打断，说「那退出吧」就挂断；桌面版可用本机语音模型。 |
| 富内容回答 | 公式、化学式、可播放的乐谱、分子、地图、3D 模型直接在对话里显示。 |
| 自己的模型 | 可以接你自己的模型服务商，不用内置模型。 |

## 下载

从 **[onigio.com/download](https://onigio.com/download)** 下载，每个安装包都标了 SHA-256 校验值。

| 平台 | 安装包 |
| --- | --- |
| Windows 10/11 x64 | `.exe` |
| Windows 10/11 ARM64 | `.exe` |
| Linux x64（Ubuntu 24.04、Debian 13 及以上） | `.deb` |
| Linux ARM64（Ubuntu 24.04、Debian 13 及以上） | `.deb` |
| macOS | 暂无，请用[网页版](https://onigio.com/ask) |

更新：应用菜单「帮助 → 检查更新」，或下载最新安装包直接覆盖安装。

## 关于这个仓库

这里放 Onigio 的公开文档、更新日志和[问题反馈](https://github.com/stareing/onigio/issues)。应用源代码不在这里。

- 遇到问题或想要新功能：[提 issue](https://github.com/stareing/onigio/issues/new/choose)。
- 安全问题请看 [SECURITY.md](SECURITY.md)，不要发公开 issue。

## 许可

本仓库文档以 [CC BY 4.0](LICENSE) 授权。Onigio 名称、标志和吉祥物不在授权范围内。
