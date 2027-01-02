# DDoveGame · DDove 游戏项目模板

**使用此模板创建自己的仓库后，直接在副本中开发。** 这里就是游戏根目录，包含客户端、业务逻辑、服务端、测试和独立的 [游戏 Wiki](Wiki/index.md)。模板默认目录为 `Projects/DDoveGame/`，实际游戏可用 `Projects/<游戏名>/`。

## 第一次使用

1. 准备 DDove 框架仓库，把自己的游戏仓库克隆到框架下的 `Projects/DDoveGame/`。已有完整工作区时直接打开该目录，无需再复制一层。
2. 在 Windows x64 上双击框架的 `Launchers/Setup.exe`。环境就绪后，在游戏根目录的 PowerShell 运行 `../../Environment/Activate.ps1`，再运行 `python ../../Tools/workspace.py check .`。版本不符时，按 `DDove.lock` 中的提交号取回对应框架版本，保留原锁。
3. 把本页标题换成游戏名，在 [游戏 Wiki](Wiki/index.md) 填写项目信息。按照 [开发流程](Wiki/目录与开发流程.md) 增加第一个功能，代码、配置和文档一起提交到自己的仓库。

## 日常开发

当前只有目录和维护工具，尚无可启动的 Godot 工程、C# 程序集或服务端。下面用背包里的药水举例说明分工。

| 今天要做的事 | 从哪里改起 |
| --- | --- |
| 换药水图标、调整背包界面 | `Client/Assets/`、`Client/Scenes/` |
| 响应点击、显示使用结果 | `Client/Scripts/` |
| 把每瓶回血量从 20 调到 30 | `Config/` |
| 满血时禁止使用，保留道具 | `Logic/` 中的使用规则和 `Tests/` 中的用例 |
| 让同一套规则在本地或服务端执行 | `LocalServer/`、`Server/` 分别接入 `Logic/` |

这些变更都可以在游戏仓库完成。只有发现多个功能都需要的通用机制有缺口，例如事件订阅无法统一释放，才需要评估是否改动 DDove 的 `Framework/Core/`。

## 协作与版本

交给 Agent 开发时从 [Agent 指南](AGENTS.md) 进入。日常玩法变更只提交游戏仓库，沿用当前框架版本。

`DDove.lock` 存放框架提交号。在游戏根目录执行 `py -3 ../../Tools/workspace.py check .` 可核对文档和框架版本。若框架检出在其他位置，请使用该检出的工具路径。
