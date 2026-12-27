<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/titan-app-icon-dark-128.png">
    <img src="assets/brand/titan-app-icon-128.png" width="92" height="92" alt="Titan">
  </picture>
</p>

<h1 align="center">Titan</h1>

<p align="center">
  <strong>EXPLORE FURTHER. STAY GROUNDED.</strong><br>
  探索更远，步步有据。
</p>

Titan 是面向实验研究的桌面工作台。你可以在本机完成 Western blot 定量与组图、免疫荧光强度分析、统计与科学绘图。使用本地分析工具、保存项目和图稿无需登录，免费使用。

[官方网站](https://www.titanlab.work/) · [使用指南](docs/README.md) · [快速上手](docs/QUICKSTART.md) · [反馈问题](https://github.com/Goodoweswin/Titan/issues)

## 下载正式版

当前正式版分别为 **[Mac 0.6.4](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.4)**、**[Windows 0.6.2](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.2)**。请按系统选择安装包及校验文件。

| 系统 | 安装包 | SHA-256 校验文件 |
| --- | --- | --- |
| macOS 14 及以上 · Apple Silicon（M 系列） | **[下载 Mac 版 · DMG · 116.5 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.4/Titan-0.6.4-macos-arm64.dmg)** | [Mac 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.4/SHA256SUMS.txt) |
| Windows 10 / 11 · x64 | **[下载 Windows 版 · EXE · 87.3 MB](https://github.com/Goodoweswin/Titan/releases/download/v0.6.2/Titan-0.6.2-windows-x64-setup.exe)** | [Windows 校验文件](https://github.com/Goodoweswin/Titan/releases/download/v0.6.2/SHA256SUMS-windows-x64.txt) |

升级前先保存工作并备份项目。已支持应用内更新的 Mac 可在 Titan 中检查更新。Windows 更新源尚未启用，从早期版本迁移请正常退出旧版，运行官方 EXE 并选择原安装目录，无需先卸载。

[安装与校验](docs/INSTALL.md) · [旧版升级](docs/releases/IN_APP_UPDATES.md) · [Mac 版本说明](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.4) · [Windows 版本说明](https://github.com/Goodoweswin/Titan/releases/tag/v0.6.2) · [全部版本](https://github.com/Goodoweswin/Titan/releases)

## 使用与帮助

- Mac 0.6.4 新增更新下载百分比、大小、等待提示和失败重试。Windows 继续使用 0.6.2，本轮没有激活 Windows 更新源。
- 全模块操作和常见问题已同步到 [GitHub 用户指南](docs/README.md)，应用内新增帮助随下次常规版本生效。
- 框选 WB 条带后松开鼠标，立即预览泳道。目标默认「沿用内参」，也可「独立识别」。未配对时保留净积分，归一化比值留空。
- 根据扣除局部背景后的积分面积建议主峰。可手动选峰或调整背景。遇到弱带、多峰或缺带时，请回到原图复核。
- 泳道操作说明集中在「帮助 → Western blot → 泳道与条带」。首页公告支持自定义封面，阅读窗口适配主题、字号和窄屏触控。

**智能体及 AI 整理仍显示「待发布」**，已有项目、对话和账户数据保留。导入 Excel 可直接使用「统计与绘图 → 导入 / 粘贴」。

![Titan 0.6.1 的 Western blot 工作台，展示九条合成泳道、条带和背景框](assets/screenshots/wb-0.6.1.jpg)

*Titan 0.6.1 界面浏览器预览。图中的九条目标泳道使用合成数据，尚未配对。*

## 从一个实验开始

第一次打开 Titan，可以选「教程」练习 WB 泳道复核，再用自己的数据新建分析。

| 要做的工作 | 操作指南 |
| --- | --- |
| 确认内参和目标、复核泳道、保存条带组图 | [Western blot](docs/USER_GUIDE.md) |
| 选择通道和区域、校正背景、按模板组图 | [免疫荧光](docs/IF_USER_GUIDE.md) |
| 导入 Excel、CSV、TSV 或粘贴数据 | [表格导入](docs/QUICKSTART.md#表格导入) |
| 读取项目结果、设置统计方法、保存图形快照 | [统计与绘图](docs/STATS_USER_GUIDE.md) |
| 安排任务、记录笔记、制作图稿 | [日历](docs/HELP_REFERENCE.md#calendar) · [科学绘图](docs/SCIENTIFIC_FIGURE_GUIDE.md) |

Mac 生产消息双向收发未实测；Windows 0.6.2 尚未完成真实账户持久登录重开与完整应用内升级验收。原发行记录中的限制仍适用。

## 反馈与许可

- [报告安装、操作或定量问题](https://github.com/Goodoweswin/Titan/issues/new?template=bug_report.yml) · [提出改进建议](https://github.com/Goodoweswin/Titan/issues/new?template=feature_request.yml) · [安全报告](SECURITY.md)
- 已公开的历史源码保留 MIT 授权。新版安装包的许可及第三方声明随安装包分发。GitHub 为新版标签生成的 Source code ZIP/TAR 提供公开发布元数据。 [历史 MIT 源码](https://github.com/Goodoweswin/Titan/tree/v0.4.5-beta.1)
- 完整的早期公开仓库已归档，可在原有提交中查看源码和开发文档。 [旧公开仓库归档](https://github.com/Goodoweswin/Titan/tree/archive/legacy-open-source) · [第三方许可](docs/THIRD_PARTY_NOTICES.md)
