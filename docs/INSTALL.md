# 安装、校验与更新

[返回首页](../README.md) · [Mac 0.6.4](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.4) · [Windows 0.6.2](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.2) · [用户指南](README.md)

| 系统 | 安装包 | SHA-256 校验文件 |
| --- | --- | --- |
| macOS 14 及以上 · Apple Silicon（M 系列） | **[下载 Mac 版 · DMG · 116.5 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.4/Titan-0.6.4-macos-arm64.dmg)** | [Mac 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.4/SHA256SUMS.txt) |
| Windows 10 / 11 · x64 | **[下载 Windows 版 · EXE · 87.3 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.2/Titan-0.6.2-windows-x64-setup.exe)** | [Windows 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.2/SHA256SUMS-windows-x64.txt) |

暂未提供 Intel Mac、Windows ARM 或 Linux 专用安装包。安装包内含计算引擎，无需另装 Python。

## 校验下载

下载与你的系统对应的安装包和校验文件。进入下载目录，运行相应命令。将输出与校验文件里**同名文件**的 64 位十六进制摘要逐位比对，英文字母大小写不影响结果。若不一致，请停止安装并重新从发布页下载。

### macOS 终端

```sh
shasum -a 256 "Titan-0.6.4-macos-arm64.dmg"
```

请对照 [SHA256SUMS.txt](https://github.com/Goodoweswin/Titan/releases/download/v0.6.4/SHA256SUMS.txt)。

### Windows PowerShell

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Titan-0.6.2-windows-x64-setup.exe"
```

请对照 [SHA256SUMS-windows-x64.txt](https://github.com/Goodoweswin/Titan/releases/download/v0.6.2/SHA256SUMS-windows-x64.txt)。

## 安装

- **macOS** 打开 DMG，把 Titan 拖到「应用程序」。也可使用发布页中的 App ZIP 解压安装。Mac 包采用临时签名，尚未完成 Apple 公证。遇到系统安全提示时，请先核对来源和校验值，参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。
- **Windows** 运行 EXE，按向导操作。安装程序会检查 Microsoft Edge WebView2，缺少时可能需要联网。系统可能显示发布者提示，请遵循所在单位的设备管理要求。

已安装旧版请先阅读[升级步骤](releases/IN_APP_UPDATES.md)。完成安装后，在「设置 → 关于 Titan」核对版本，再按[快速上手](QUICKSTART.md)练习。

## 发布页中的其他文件

- `.app.tar.gz` 与 `.sig` 供 Mac 应用内更新使用。手动安装推荐 DMG。
- `third-party.zip` 包含对应平台的第三方许可。
- GitHub 自动生成的 Source code 压缩包仅含该标签下的公开分发元数据，不能用于安装桌面应用。

本轮只同步指南，未重新安装客户端。Windows 正式更新源未启用；原发行的登录恢复与升级验收限制继续适用，见[升级指南](releases/IN_APP_UPDATES.md)。
