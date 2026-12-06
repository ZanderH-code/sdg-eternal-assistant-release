# SD高达G世代 永恒 日常助手（发布页）

《SD高达G世代 永恒》（国际服 `com.bandainamcoent.gget_WW`）的日常自动化工具，界面使用 [MFAAvalonia](https://github.com/MaaXYZ/MFAAvalonia)，基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework)。

本仓库只用于发布安装包和自动更新，不含源码。

**纯视觉识别 + 标准输入**：不读内存、不改游戏文件、不绕过任何防护。

## 下载与使用

1. 安装 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)（MFAAvalonia 需要）。
2. 在 [Releases](../../releases/latest) 下载 `SDGEternalAssistant-win-x86_64-vX.Y.Z.zip`，解压到任意目录。
3. 启动 MuMu 模拟器（分辨率 1280×720），游戏语言设为简体中文，账号已登录。
4. 运行 `MFAAvalonia.exe`，控制器选「MuMu 模拟器（ADB）」，勾选任务或选预设「每日全套」，开始。

发布包自带 Python，不需要另装。首次运行时 Windows 防火墙询问网络权限，勾选「专用网络」即可（界面与 Agent 之间的本机通信）。

## 更新

每次打开 MFA 会检查本仓库的最新版本，有新版时弹出「资源更新」提示，点「更新」后显示进度条，完成后自动重启；设置和数据都会保留。可在「设置 → 更新设置 →「自动检测更新」」关闭。

## 覆盖的日常

启动游戏、领取礼物、战舰巡航收取、强化培育关卡一次略过、扫荡 HARD 关卡、领取使命奖励。

不做：抽卡、购买、强化等消耗资源的操作；手动战斗。

使用自动化工具可能违反游戏的用户协议，风险自负。
