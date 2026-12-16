# Titan

**ENGINEER SOLUTIONS. ADVANCE BIOLOGY.**  
以工程之力，推动生物学突破。

Titan 是面向实验研究的桌面工作台。你可以在本机完成 Western blot 定量与组图、免疫荧光强度分析、统计与科学绘图。使用本地分析工具、保存项目和图稿无需登录，免费使用。

[官方网站](https://www.titanlab.work/) · [使用指南](https://www.titanlab.work/guide) · [快速上手](docs/QUICKSTART.md) · [反馈问题](https://github.com/Goodoweswin/Titan/issues)

## 下载正式版

**[Titan 0.6.0](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.0)** 适用于 Apple Silicon Mac 和 Windows x64。请按系统选择安装包及对应的校验文件。

| 系统 | 安装包 | SHA-256 校验文件 |
| --- | --- | --- |
| macOS 14 及以上 · Apple Silicon（M 系列） | **[下载 Mac 版 · DMG · 100.6 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.0/Titan-0.6.0-macos-arm64.dmg)** | [Mac 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.0/SHA256SUMS.txt) |
| Windows 10 / 11 · x64 | **[下载 Windows 版 · EXE · 86.7 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.0/Titan-0.6.0-windows-x64-setup.exe)** | [Windows 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.0/SHA256SUMS-windows-x64.txt) |

升级前先保存工作并备份项目。已支持应用内更新的 Mac 可在 Titan 中检查更新。Windows 请正常退出旧版，运行新版 EXE 并选择原安装目录，无需先卸载。

[安装与校验](docs/INSTALL.md) · [旧版升级](docs/releases/IN_APP_UPDATES.md) · [版本说明](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.0) · [全部版本](https://github.com/Goodoweswin/Titan/releases)

## 0.6.0 有哪些变化

- 从统计首页搜索最近分析或已保存的数据表，点表名即可继续工作。
- 在「设置 → 外观」选择八种主题色之一，预览字号。重新打开应用后保留设置。
- 账户页可以查看本机留存的用量回执与工作条目数。平台额度以平台记录为准。

**智能体及 AI 整理仍显示「待发布」**，已有项目、对话和账户数据保留。导入 Excel 可直接使用「统计与绘图 → 导入 / 粘贴」。

![Titan 0.6.0 的 Western blot 工作台，展示九条合成泳道、条带和背景框](assets/screenshots/wb-0.6.0.jpg)

*Titan 0.6.0 界面浏览器预览。示例图像为合成数据。*

## 从一个实验开始

第一次打开 Titan，可以选「教程」练习 WB 泳道复核，再用自己的数据新建分析。

| 要做的工作 | 操作指南 |
| --- | --- |
| 确认内参和目标、复核泳道、保存条带组图 | [Western blot](docs/USER_GUIDE.md) |
| 选择通道和区域、校正背景、按模板组图 | [免疫荧光](docs/IF_USER_GUIDE.md) |
| 导入 Excel、CSV、TSV 或粘贴数据 | [表格导入](docs/QUICKSTART.md#表格导入) |
| 读取项目结果、设置统计方法、保存图形快照 | [统计与绘图](docs/STATS_USER_GUIDE.md) |
| 安排任务、记录笔记、制作图稿 | [日历](https://www.titanlab.work/guide#calendar) · [科学绘图](https://www.titanlab.work/guide#figure) |

## 反馈与许可

- [报告安装、操作或定量问题](https://github.com/Goodoweswin/Titan/issues/new?template=bug_report.yml) · [提出改进建议](https://github.com/Goodoweswin/Titan/issues/new?template=feature_request.yml) · [安全报告](SECURITY.md)
- 已公开的历史源码保留 MIT 授权。新版安装包的许可及第三方声明随安装包分发。GitHub 为新版标签生成的 Source code ZIP/TAR 提供公开发布元数据。 [历史 MIT 源码](https://github.com/Goodoweswin/Titan/tree/v0.4.5-beta.1)
- 完整的早期公开仓库已归档，可在原有提交中查看源码和开发文档。 [旧公开仓库归档](https://github.com/Goodoweswin/Titan/tree/archive/legacy-open-source) · [第三方许可](docs/THIRD_PARTY_NOTICES.md)
