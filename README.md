# 软件速查 · ToolShelf

在 Windows 上按 **Ctrl + Alt + J**，输入软件名、拼音或首字母就能打开应用。

**[下载最新版 ToolShelf.exe](https://github.com/Duming23/ToolShelf-Releases/releases/latest/download/ToolShelf.exe)**　·　[版本说明与签名清单](https://github.com/Duming23/ToolShelf-Releases/releases/latest)

## 第一次安装

适用于 64 位 Windows 10 / 11，使用系统的 .NET Framework 4.8。无需 GitHub 账号。

1. 下载上方的 `ToolShelf.exe` 并双击运行。请核对仓库名称和发布页上的 SHA-256。
2. 确认安装后，程序会在当前用户下建立开始菜单和登录自启入口，首次扫描本机软件可能需要几秒。
3. 按 **Ctrl + Alt + J** 切换显示和隐藏。按 **Ctrl + Tab** 打开完整分类界面。

| 操作 | 快捷键 |
| --- | --- |
| 选择并启动 | ↑ ↓，Enter |
| 选择语言、版本或套件工具 | Alt + ↓ |
| 收藏或取消收藏 | Ctrl + D |
| 修改分类、设置别名、隐藏、打开所在目录 | 右键或 Shift + F10 |
| 隐藏到托盘 | Esc |

## 更新与隐私

默认启动约 35 秒后检查一次更新，此后每 6 小时检查一次。发现较新的正式版后，程序会下载并校验签名和文件摘要，在窗口隐藏且没有编辑或扫描任务时重启。托盘右键可手动检查，也可关闭自动更新。离线时可使用已安装版本。

软件目录、别名、收藏、隐藏状态和启动次数保存在本机。更新请求只读取本仓库的发布文件，不上传软件清单或使用记录。更新签名用于验证软件速查后续下载的版本，首次下载的程序未附带 Windows Authenticode 证书。

## 退出与卸载

在托盘菜单选择「退出软件速查」。需要卸载时，可移除开始菜单和 `shell:startup` 中指向软件速查的快捷方式，再移除 `%LOCALAPPDATA%\ToolShelfCN\ToolShelf.exe`。同目录下的个人配置可保留，重新安装时可继续使用。
