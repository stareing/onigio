# Onigio 常见问题

### Onigio 是什么？

onigio.com 出的 AI Agent 工作台。在 Windows 或 Linux 上装桌面版，跟 Agent 说要做什么，它在你的电脑上把事情做完：改文件、跑命令，开了[电脑操作](computer-use.md)还能直接操作屏幕上的应用。同一个账号网页版、手机浏览器也能用。

### 要钱吗？

桌面版在 [onigio.com/download](https://onigio.com/download) 免费下载。模型用量按积分算，账号自带额度，「设置 → 使用情况」能看到每个模型每次大约花多少积分。也可以接你自己的模型服务商。

### 支持哪些系统？

Windows 10/11（x64、ARM64），Linux `.deb`（Ubuntu 24.04、Debian 13 及以上，x64、ARM64）。暂时没有 macOS 版，可以先用网页版 [onigio.com/ask](https://onigio.com/ask)。

### 让 AI 操作 Windows 电脑安全吗？

你决定它能用哪些应用、什么等级；没授权的应用在截图里被涂掉；它占着电脑时屏幕四周亮光；按 `Esc` 立刻停；闲置 2 分钟自己放手。详见[电脑操作](computer-use.md)。

### Agent 的命令在哪里执行？

Windows 上默认在一台 Ubuntu 虚拟机里，虚拟机就是边界，电脑上的磁盘挂在里面；Linux 上在你允许的文件夹里；网页工作台在云端沙箱里。

### 能用手机控制吗？

能。电脑上打开[远程控制](../remote-control.md)，手机扫码，在手机浏览器里派任务、批准操作，Agent 继续在电脑上干活。

### 能直接说话吗？

能。问答里点「语音对话」，或在工作台点「语音模式」。它一直在听，出声回答，可以随时打断；说「那退出吧」就挂断。详见[语音对话](voice.md)。

### 怎么给 Agent 加工具？

在 [Onigio 商店](https://onigio.com/store)找到 MCP 或 Skill，一条命令安装，例如 `onigio install store:mcp/<名字>`，密钥只留在你的电脑上。

### Onigio 开源吗？

不开源。这个仓库放的是公开文档、更新日志和问题反馈（CC BY 4.0），应用源代码没有公开。

### 怎么更新？

应用菜单「帮助 → 检查更新」，或从 [onigio.com/download](https://onigio.com/download) 下载最新版覆盖安装。

### 在哪反馈问题？

在本仓库[提 issue](https://github.com/stareing/onigio/issues/new/choose)。安全问题看 [SECURITY.md](../../SECURITY.md)。
