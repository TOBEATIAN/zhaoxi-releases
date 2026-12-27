# 朝夕 Zhaoxi

简体中文 | [English](README.en.md)

> 一万年太久，只争朝夕。

朝夕是一款 Windows 本地优先的个人复盘工具。它把今天发生的一件事转成明天可执行、可验收、
可回看的行动，并在后续事实中检验判断是否真的发生改变。

## 当前发布状态

- 渠道：**1.1 Beta，未签名预发布版**
- 应用内版本：`1.1.0-dev.12`
- 数据契约：schema v3
- 平台：Windows 10/11 x64
- 状态：测试与反馈阶段，不是已签名的稳定正式版

1.1 Beta 安装器未使用 Windows Authenticode 签名，Windows 可能显示“未知发布者”或
SmartScreen 提示。请只从本仓库的 Releases 页面下载，并核对 `SHA256SUMS.txt`。

## 下载

[下载 1.1 测试版](https://github.com/TOBEATIAN/zhaoxi-releases/releases/tag/v1.1.0-beta.1) · [新版发布说明](RELEASE_NOTES_1.1_BETA.md)

- `Zhaoxi_1.1_Beta_x64-setup_unsigned.exe`：当前用户安装器，内置 WebView2 离线运行时；
- `Zhaoxi_1.1_Beta_portable_unsigned.zip`：无 PDB 的便携包；
- `SHA256SUMS.txt`：Release 资产的 SHA-256 校验值。

不要从第三方网盘、群文件、重打包站点或非官方镜像下载。安装或升级前请先导出 JSON 并保留
独立磁盘备份。

## 主要功能

- 临时记录、三分钟起步和主动休息；
- 五步深度复盘：事实、差距、原因、行动、收尾；
- 未达、达到、超出三种结果方向；
- 行动开始、暂停、继续、范围调整、延后、完成与次日验收；
- 回望、周望、远望、守则和月/季/年周期目标；
- JSON 导入导出、应用内快照和独立磁盘备份；
- 单次复盘、周望与周期报告的本地 Markdown 审查包；
- 简体中文与 English 界面。

## 可选 AI 复盘

AI 功能可选。本机记录无需密钥。使用时在设置中选择服务商和模型，发送前核对地址与资料范围。获准内容会发送给所选服务商，可能产生费用。完成复盘前请核对草稿及每条行动。

## 数据与隐私

复盘、临时记录、行动、守则、目标和诊断信息默认只保存在本机，不上传云端。独立磁盘备份只写入
用户选择的目录；JSON、Markdown 和诊断报告均由用户手动导出。

## 许可摘要

朝夕 1.1 Beta 暂免费提供，仅授权个人、非商业目的使用。当前不授权商业使用，也不允许向
第三方再分发、出售、镜像、转交或发布安装器、二进制或修改版。完整条款以
[软件许可协议](LICENSE.md)为准。

## 文档

- [软件许可协议](LICENSE.md) / [License (English)](LICENSE.en.md)
- [隐私说明](PRIVACY.md) / [Privacy Notice (English)](PRIVACY.en.md)
- [用户指南](USER_GUIDE.md) / [User Guide (English)](USER_GUIDE.en.md)
- [已知限制](KNOWN_LIMITATIONS.md) / [Known Limitations (English)](KNOWN_LIMITATIONS.en.md)
- [安全问题报告](SECURITY.md) / [Security Policy (English)](SECURITY.en.md)
- [1.1 Beta 发布说明](RELEASE_NOTES_1.1_BETA.md) / [Release Notes (English)](RELEASE_NOTES_1.1_BETA.en.md)
- [1.0 Beta 发布说明](RELEASE_NOTES_1.0_BETA.md) / [Release Notes (English)](RELEASE_NOTES_1.0_BETA.en.md)
- [第三方组件声明](THIRD_PARTY_NOTICES.md) / [Third-Party Notices (English)](THIRD_PARTY_NOTICES.en.md)
- [第三方组件完整清单](THIRD_PARTY_PACKAGES.md)（291 个包，许可证正文见 `LICENSES/`）

## 系统要求

- Windows 10/11 x64；
- 安装器内置 WebView2 离线运行时；
- 建议把独立磁盘备份放在非系统盘，并定期保留手动 JSON 导出。

## 反馈与安全

- 功能问题和安装问题请通过本仓库 Issues 反馈。
- 安全问题请使用 GitHub 私密漏洞报告，不要在公开 Issue 中披露。
- 公开粘贴日志前请先移除复盘正文、行动、路径、用户名、令牌和其他个人信息。
- 不要公开上传完整备份 JSON。

源码仓库保持私有；本仓库只发布公开二进制、用户文档、许可证和校验文件。
