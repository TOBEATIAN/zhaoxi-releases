# 朝夕 1.0 Beta 发布说明

发布标签：`v1.0.0-beta.1`  
应用内版本：`1.0.0`  
数据契约：schema v3  
发布日期：2026-12-14  
渠道：GitHub 预发布（Pre-release），未签名

## 重要说明

这是朝夕 1.0 的首个公开 Beta，不是已签名的稳定正式版。安装器和主程序均未进行 Windows
Authenticode 签名，Windows 可能显示“未知发布者”或 SmartScreen 提示。

应用内“关于”和安装元数据仍显示 `1.0.0`，因为已有真实备份写入了 `appVersion = 1.0.0`。
GitHub 发布标签使用 `v1.0.0-beta.1` 表示未签名 Beta 渠道；不要把应用内版本误认为稳定正式版。

## 本版包含

- 临时记录、三分钟起步、主动休息与五步深度复盘；
- 未达、达到、超出三种结果方向；
- 行动开始、暂停、继续、范围调整、延后、完成和次日验收；
- 回望、周望、远望、守则和月度、季度、年度目标；
- 原因矩阵、5Why、GRAI 审计与本地证据检查；
- 本机存储、快照、JSON 导入导出和 schema v1/v2/v3 兼容；
- Windows 独立磁盘自动备份、原生另存为、通知、托盘和单实例；
- 简体中文与 English；
- 单次复盘、周望和周期报告的本地 Markdown 外部 AI 审查包。

## 本版不包含

- 内置 AI 复盘陪练、BYOK、API Key、模型供应商请求或 AI 自动回填；
- MCP、Codex Skill 或跨 Agent 接入；
- 账号、云同步、移动端、多人协作；
- 正式 HTTPS 自动更新、自动回滚和代码签名。

“导出给外部 AI”只在本机生成 Markdown。朝夕不会发送或上传文件。

## 下载资产

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `Zhaoxi_1.0_Beta_x64-setup_unsigned.exe` | 302,098,235 字节 | `5D7BC6C164415D95AF08FBEDE1865B25EC224E338702C88C9067A11081B363DC` |
| `Zhaoxi_1.0_Beta_portable_unsigned.zip` | 5,005,717 字节 | `6795BC73802BB33181CA74941A1EF1ED6811764AFA96CD79FC14D8529EEDE150` |
| `Zhaoxi_1.0_Beta_LICENSES.zip` | 304,543 字节 | `3309E30C0D7C87391CA619739D0C0565938D7CECD04890FF471A01F313F4B58B` |

发布时同时提供 `SHA256SUMS.txt`。许可证 ZIP 单独收集双语 EULA、第三方声明、完整包清单和
`LICENSES/` 原文，便于离线审阅。请只从本仓库 Releases 下载，不要使用第三方镜像、网盘或
重打包文件。

## 安装

1. 下载 Beta 安装器和 `SHA256SUMS.txt`。
2. 核对安装器 SHA-256。
3. 运行安装器，完成当前用户安装。
4. 首次启动后先设置独立磁盘备份目录，再开始记录。

安装器内置 WebView2 离线运行时。也可以解压便携 ZIP 后直接运行其中的 `zhaoxi.exe`；
便携包同时包含最终版中英文文档、第三方许可证清单与 `LICENSES/` 正文。

## 校验

```powershell
Get-FileHash -Algorithm SHA256 '.\Zhaoxi_1.0_Beta_x64-setup_unsigned.exe'
```

结果应与 `SHA256SUMS.txt` 完全一致。不要仅凭文件名或界面外观判断是否为官方版本。

## 数据与升级

- 应用继续使用 schema v3，可读取已有 alpha.20、alpha.21 功能边界与 alpha.28 的兼容数据。
- 历史 AI 字段为兼容性保留，不会在 1.0 中显示入口、执行请求或自动回填。
- 导入、恢复或删除前必须先成功创建安全快照；升级、重装前请另外导出 JSON。
- Beta 仍可能存在问题。不要把 Beta 或单块磁盘作为重要数据的唯一保存位置。

## 已知限制

- 仅支持 Windows 10/11 x64。
- 当前 Beta 未签名，采用手动下载更新。
- 不提供附件、音频、图片证据、账号、云同步、移动端或多人协作。
- 完整说明见用户指南、隐私说明、已知限制和软件许可协议。

## 许可与隐私

Beta 暂免费，仅授权个人、非商业目的使用；当前不允许商业使用或向第三方再分发。请阅读
[软件许可协议](LICENSE.md)、[隐私说明](PRIVACY.md)及[第三方组件声明](THIRD_PARTY_NOTICES.md)。
第三方组件清单共 291 个包，许可证正文位于 `LICENSES/`；完整依赖映射见
[THIRD_PARTY_PACKAGES.md](THIRD_PARTY_PACKAGES.md)。本说明的中文与英文版本如有歧义，
以适用的正式许可证文本及强制法律为准。
