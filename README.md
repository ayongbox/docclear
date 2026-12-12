# DocClear

**本地优先的敏感信息脱敏工具** —— 截图、PDF、Word、Excel、CSV、Markdown 里的身份证号、银行卡、手机号、人脸，
OCR 自动识别，一键抹除。所有处理 100% 在本地完成，数据不出你的电脑。

![DocClear 应用界面：OCR 实时检测出示例文档中的 9 处敏感信息](docs/images/app-hero.png)

## 下载

前往 [Releases](../../releases/latest) 获取最新安装包，或前往官网 <https://docclear.dao123.vip/> 下载：

| 平台 | 安装包 |
|---|---|
| Windows | `.exe`（NSIS 安装包） |
| macOS（Intel + Apple Silicon 通用） | `.dmg` |
| Linux | `.deb` / `.AppImage` |
| CLI / MCP 服务 | 各平台 `.tar.gz` / `.zip` |

> macOS 首次打开若提示「无法验证开发者 / 已损坏」（应用未做 Apple 公证，属正常）：
>
> 方法一：拖入「应用程序」后右键点图标 →「打开」即可（仅首次）。
>
> 方法二：若右键打开仍被拦截，终端执行 `xattr -dr com.apple.quarantine /Applications/DocClear.app` 后正常双击启动。

## 使用文档

详细操作说明见 [使用指南](docs/使用指南.md)（桌面端 / CLI / MCP / Web API）。

各版本新增与修复内容见 [更新记录](CHANGELOG.md)；单个版本的发布说明同样展示在
[Releases](../../releases) 页面。

## 特性

- 🔍 OCR 自动检测敏感信息（证件号 / 银行卡 / 手机号 / 人脸等）
- 📄 PDF、Word、Excel、CSV、Markdown、图片多格式；Office 文档**原格式脱敏**，排版不变
- 🖥️ 桌面应用 + CLI + MCP 服务（可接入 AI 助手自动脱敏）
- 🔒 完全本地运行，无需联网，无需上传
- 📋 操作审计日志：CLI / Web API 每次扫描、脱敏自动留痕（文件哈希、规则、结果），可查询且不含原文
- 🆓 社区版永久免费

## 说明

本仓库为 DocClear 官方**构建与发布渠道**。
问题反馈与商务合作请通过官网联系。
