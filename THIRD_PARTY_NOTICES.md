# 朝夕 1.1 Beta 第三方组件声明

生成日期：2026-12-14
适用产品：朝夕 1.1 Beta（应用版本 `1.1.0-dev.12`，Windows x64）

本软件包含第三方开源组件。各组件继续受其各自许可证约束；朝夕软件许可协议不改变第三方组件许可证赋予你的权利。本文件与 `LICENSES/` 中的原文用于提供归属与许可证声明。

## 主要运行组件

| 用途 | 锁定版本 |
|---|---|
| Tauri desktop runtime and APIs | tauri 2.11.2 |
| Notification plugin | tauri-plugin-notification 2.4.0; tauri-plugin 2.6.2 |
| Windows notifications | notify-rust 4.18.0 |
| Native file dialogs | rfd 0.16.0 |
| HTTP client | reqwest 0.12.28 |
| Serialization | serde 1.0.228; serde_json 1.0.150 |
| SHA-256 | sha2 0.10.9 |
| Cryptography | ring 0.17.14 |
| Windows bindings and registry | windows-sys 0.59.0; windows-sys 0.60.2; windows-sys 0.61.2; winreg 0.55.0 |
| WebView2 Rust bindings | webview2-com 0.38.2; webview2-com-macros 0.8.1; webview2-com-sys 0.38.2 |

**Microsoft Edge WebView2 Runtime** 是 Microsoft 的软件，受 Microsoft 自身分发与许可条款约束，不属于上表 Rust 绑定包的 MIT 许可范围。安装器内置其离线运行时。官方说明：<https://learn.microsoft.com/microsoft-edge/webview2/>。

## 完整依赖与许可证正文

- 完整依赖清单共 **291** 个第三方包： [THIRD_PARTY_PACKAGES.md](THIRD_PARTY_PACKAGES.md)。
- 去重后的许可证、版权与 NOTICE 原文共 **193** 份，位于 [LICENSES/](LICENSES/)。
- 清单由最终 `Cargo.lock` 的 Windows x64 依赖图离线生成；每个包均列出 SPDX 表达式和正文链接。

## 补充取得的上游许可证

以下 11 个 crates.io 包在元数据中声明了 SPDX 许可证，但发布的 crate 包内未附许可证文件。其正文从对应上游仓库（2026-12-14 访问的默认分支提交）或同版标准文本补充：

| 包 | SPDX | 上游来源 | 补充文件 | 上游提交/说明 |
|---|---|---|---|---|
| `alloc-stdlib` 0.2.2 | BSD-3-Clause | dropbox/rust-alloc-no-stdlib | `LICENSE` | `0a81fd6928ea3b33c8cd484aa4575d50ffb98012` |
| `selectors` 0.36.1 | MPL-2.0 | servo/stylo (selectors source headers); canonical text from cssparser 0.36.0 | `LICENSE` (MPL-2.0) | MPL-2.0 standard text |
| `tauri-plugin` 2.6.2 | Apache-2.0 OR MIT | tauri-apps/tauri | `LICENSE-APACHE-2.0`, `LICENSE-MIT` | `f5702eddfb05dd99207091e3e2ff562f322f93d7` |
| `unic-char-property`, `unic-char-range`, `unic-common`, `unic-ucd-ident`, `unic-ucd-version` 0.9.0 | MIT OR Apache-2.0 | open-i18n/rust-unic | each crate's `COPYRIGHT.md`, `LICENSE-APACHE`, `LICENSE-MIT` | `37bd705602b5d3a87e44a6b7819906ab588e22ac` |
| `webview2-com` 0.38.2, `webview2-com-macros` 0.8.1, `webview2-com-sys` 0.38.2 | MIT | wravery/webview2-rs | `LICENSE` | `edc2caf886175ccaebe86078c9cfe1ae2a187328` |

说明：上游默认分支提交用于确认公开许可证原文；它不等同于 crates.io 发布包的构建提交。`tauri-plugin` 等包源码文件头亦保留了 SPDX 与版权标识。

## 无担保与责任

第三方组件按其各自许可证“按现状”提供。各许可证中的免责、责任限制、专利与署名条款仅适用于对应组件；完整措辞以 `LICENSES/` 原文为准。
