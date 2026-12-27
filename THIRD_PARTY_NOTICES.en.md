# Zhaoxi 1.1 Beta Third-Party Notices

Generated: 2026-12-14
Product: Zhaoxi 1.1 Beta (application version `1.1.0-dev.12`, Windows x64)

This software includes third-party open-source components. Each component remains governed by its own license. The Zhaoxi Software License does not alter rights granted by third-party component licenses. This notice and `LICENSES/` provide attribution and license texts.

## Principal runtime components

| Purpose | Locked versions |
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

**Microsoft Edge WebView2 Runtime** is Microsoft software governed by Microsoft's own distribution and license terms. It is not covered by the MIT license of the Rust binding crates above. The installer includes the offline runtime. Official information: <https://learn.microsoft.com/microsoft-edge/webview2/>.

## Full dependency and license texts

- Complete third-party inventory (291 packages): [THIRD_PARTY_PACKAGES.md](THIRD_PARTY_PACKAGES.md).
- 193 deduplicated license, copyright, and NOTICE texts: [LICENSES/](LICENSES/).
- The inventory is generated offline from the final `Cargo.lock` dependency graph for Windows x64; every package lists its SPDX expression and links to its license texts.

## Supplemental upstream license texts

The following 11 crates.io packages declare SPDX licenses in metadata but did not include license files in the published crate archives. Their texts were supplied from the corresponding upstream repository (default-branch commits accessed on December 14, 2026) or the same standard license text:

| Package | SPDX | Upstream source | Supplied file(s) | Upstream commit / note |
|---|---|---|---|---|
| `alloc-stdlib` 0.2.2 | BSD-3-Clause | dropbox/rust-alloc-no-stdlib | `LICENSE` | `0a81fd6928ea3b33c8cd484aa4575d50ffb98012` |
| `selectors` 0.36.1 | MPL-2.0 | servo/stylo (selectors source headers); canonical text from cssparser 0.36.0 | `LICENSE` (MPL-2.0) | MPL-2.0 standard text |
| `tauri-plugin` 2.6.2 | Apache-2.0 OR MIT | tauri-apps/tauri | `LICENSE-APACHE-2.0`, `LICENSE-MIT` | `f5702eddfb05dd99207091e3e2ff562f322f93d7` |
| `unic-char-property`, `unic-char-range`, `unic-common`, `unic-ucd-ident`, `unic-ucd-version` 0.9.0 | MIT OR Apache-2.0 | open-i18n/rust-unic | each crate's `COPYRIGHT.md`, `LICENSE-APACHE`, `LICENSE-MIT` | `37bd705602b5d3a87e44a6b7819906ab588e22ac` |
| `webview2-com` 0.38.2, `webview2-com-macros` 0.8.1, `webview2-com-sys` 0.38.2 | MIT | wravery/webview2-rs | `LICENSE` | `edc2caf886175ccaebe86078c9cfe1ae2a187328` |

Note: upstream default-branch commits were used to verify the public license text; they are not represented as the build commits of the crates.io packages. Source headers in packages such as `tauri-plugin` also retain SPDX and copyright notices.

## Warranty and liability

Third-party components are provided under their respective licenses on an "as is" basis. Warranty, liability, patent, and attribution terms apply only to the corresponding component; the controlling wording is the original text under `LICENSES/`.
