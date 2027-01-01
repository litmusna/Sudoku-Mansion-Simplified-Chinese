# 数独庄园 | Sudoku Mansion 简体中文汉化补丁

**简体中文** · [English](README.en.md)

**[下载汉化包 V1.7.4.1（ZIP）](https://github.com/litmusna/Sudoku-Mansion-Simplified-Chinese/releases/download/V1.7.4.1/SudokuMansion-CN-V1.7.4.1.zip)**

[发布说明](https://github.com/litmusna/Sudoku-Mansion-Simplified-Chinese/releases/tag/V1.7.4.1) · [Steam 游戏页面](https://store.steampowered.com/app/5005590/)

这是《Sudoku Mansion》的非官方简体中文补丁，适用于 **Windows 上的 Steam 正式版 1.7.4（Build 27838280）**。压缩包不含游戏本体，请先在 Steam 安装《Sudoku Mansion》。

汉化范围包括主菜单、设置、教程、数独规则、解题提示和全部 57 个官方房间的文字，也包括庄园编辑器和游戏内的创意工坊界面。

若有任何翻译问题或者侵权行为，请通过邮箱litmuswwq\@gmail.com联系我。我本人正在游玩这个游戏，在达到100%探索度之后可能会考虑人工核对中文补丁内容，提升翻译精度、试图做到信达雅，参与开发者发布的语言包计划，届时该项目才会走向正规。

## 配置

1. 退出游戏，等 Steam 云同步完成。
2. 完整解压 `SudokuMansion-CN-V1.7.4.1.zip`。
3. 双击 `SudokuMansion-CN-Setup.exe`，核对安装器自动找到的游戏目录和版本。
4. 保持勾选 **将简体中文设为默认语言**，点击 **安装汉化**。
5. 安装完成后，照常从 Steam 或原来的快捷方式启动游戏。

看到主菜单上的 **数独庄园** 和 **开始游戏** 就说明汉化已生效。无需修改 Steam 启动选项，也不用每次运行安装器。

![汉化效果](images/a.png)

![语言选择](images/b.png)

下面的这张图可能包含剧透信息。

![游戏画面（可能含剧透）](images/c.png)

## 安装器找不到游戏怎么办？

1. 在 Steam 库中右键点击《Sudoku Mansion》，选择 **管理 → 浏览本地文件**。
2. 回到安装器，点击 **浏览…**，选中刚才打开的文件夹。该文件夹里应有 `Sudoku Mansion.exe`。
3. 点击 **检查状态**，确认版本兼容后再安装。

## 切换语言

* 从英文切换到简体中文，选择 **Options → Language → 简体中文**。
* 从中文切换到英文，选择 **选项 → 语言 → English**。

你也可以在设置及开启存档时选择语言。Steam 云同步有时会带回另一台电脑上的语言设置。遇到这种情况，在游戏里重新选择语言即可。

![语言选择](images/b.png)

## 修复与卸载

请保留安装器和游戏目录里的 `SudokuMansion-CN.backup` 文件夹。安装器需要这份备份才能恢复原文件。

操作前先退出游戏，再运行安装器。

| 想做什么                | 点击哪个按钮   | 会发生什么                |
| ------------------- | -------- | -------------------- |
| 查看版本与安装情况           | **检查状态** | 显示当前游戏版本、汉化状态和兼容性提示。 |
| 恢复被 Steam 文件验证覆盖的汉化 | **修复汉化** | 在同一游戏版本上重新部署补丁。      |
| 移除补丁                | **卸载汉化** | 恢复原文件，保留解谜进度和其他设置。   |

Steam 更新游戏后，请先点击 **检查状态**。如果提示版本不兼容，请等待适配新版本的补丁，不要手动覆盖文件。

## 核对下载文件

安装器没有数字签名。请下载发布页里的 `SudokuMansion-CN-V1.7.4.1.zip`。

在下载目录打开 PowerShell，运行以下命令计算 ZIP 文件的 SHA-256 校验值。

```powershell
Get-FileHash .\SudokuMansion-CN-V1.7.4.1.zip -Algorithm SHA256
```

请将结果与下方的校验值比对。字母大小写不影响比对结果。如果两者不一致，请勿运行安装器。

```text
bbf530b5d1d47ba2d181eb03267f516656fd68d483926a3c87e0188921077858
```

