# Sudoku Mansion | Simplified Chinese patch

[简体中文](README.md) · **English**

**[Download the patch (V1.7.4.1, ZIP)](https://github.com/litmusna/Sudoku-Mansion-Simplified-Chinese/releases/download/V1.7.4.1/SudokuMansion-CN-V1.7.4.1.zip)**

[Release notes](https://github.com/litmusna/Sudoku-Mansion-Simplified-Chinese/releases/tag/V1.7.4.1) · [Game on Steam](https://store.steampowered.com/app/5005590/)

This unofficial patch adds Simplified Chinese to *Sudoku Mansion*. It supports the full game on Steam for Windows, **version 1.7.4 (build 27838280)**. The ZIP file does not include the game. Install the game through Steam first.

The patch translates the main menu, settings, tutorials, Sudoku rules, hints, and text in all 57 official rooms. It also translates the mansion editor and the Steam Workshop menus in the game.

If you find a translation error or believe the patch infringes your rights, email me at litmuswwq\@gmail.com. I play *Sudoku Mansion* myself. Once I reach 100% exploration, I may review the Chinese text by hand. I aim for an accurate translation that reads naturally and captures the style of the original. I may also join the developer’s language pack program. Only then will I consider this a formal project.

## Setup

1. Close the game. Wait for Steam Cloud to finish the sync.
2. Extract all the files from `SudokuMansion-CN-V1.7.4.1.zip`.
3. Double-click `SudokuMansion-CN-Setup.exe`. Make sure the installer shows the correct game folder and version.
4. Keep **将简体中文设为默认语言** (Set Simplified Chinese as the default language) selected. Click **安装汉化** (Install).
5. After the installation, start the game from Steam or your usual shortcut.

If the main menu shows **数独庄园** and **开始游戏** (Play), the patch works. You do not need to change the Steam launch options or run the installer each time.

![Simplified Chinese interface](images/a.png)

![Language selection](images/b.png)

The next screenshot may contain spoilers.

![Game screenshot (possible spoilers)](images/c.png)

## What if the installer cannot find the game?

1. In your Steam library, right-click *Sudoku Mansion*. Select **Manage → Browse local files**.
2. In the installer, click **浏览…** (Browse). Select the folder that Steam opened. It must contain `Sudoku Mansion.exe`.
3. Click **检查状态** (Check status). Make sure the patch supports your game version before you install it.

## Change the language

* To switch from English to Simplified Chinese, select **Options → Language → 简体中文**.
* To switch from Simplified Chinese to English, select **选项 → 语言 → English**.

You can also select a language in the settings or when you open a save slot. Steam Cloud can restore the language setting from another computer. If this occurs, select your language again in the game.

![Language selection](images/b.png)

## Repair or remove the patch

Keep the installer. Leave the `SudokuMansion-CN.backup` folder in the game directory. The installer needs this backup to restore the original files.

Close the game before you run the installer again.

| Task | Button | Result |
| --- | --- | --- |
| Examine the installation | **检查状态** (Check status) | The installer shows the game version, patch status, and compatibility information. |
| Repair the patch after Steam file verification | **修复汉化** (Repair) | The installer applies the patch again to the same game build. |
| Remove the patch | **卸载汉化** (Uninstall) | The installer restores the original files and keeps your game progress and other settings. |

After a game update, click **检查状态** (Check status) first. If the game version is incompatible, wait for a compatible patch. Do not replace the files manually.

## Check the download

The installer has no digital signature. Download `SudokuMansion-CN-V1.7.4.1.zip` from the release page.

Open PowerShell in the download folder. Run this command to calculate the SHA-256 hash of the ZIP file.

```powershell
Get-FileHash .\SudokuMansion-CN-V1.7.4.1.zip -Algorithm SHA256
```

Compare the result with the value below. Ignore differences between uppercase and lowercase letters. If the values differ, do not run the installer.

```text
bbf530b5d1d47ba2d181eb03267f516656fd68d483926a3c87e0188921077858
```

