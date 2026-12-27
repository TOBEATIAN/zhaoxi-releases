# Zhaoxi

[简体中文](README.md) | English

> A thousand years is too long; seize the day.

Zhaoxi is a local-first personal review tool for Windows. It turns one thing that happened today
into an action you can execute, verify, and revisit tomorrow, then checks that action against
later evidence.

## Current release status

- Channel: **1.1 Beta, unsigned prerelease**
- In-app version: `1.1.0-dev.12`
- Data contract: schema v3
- Platform: Windows 10/11 x64
- Status: beta testing and feedback, not a signed stable release

The 1.1 Beta installer is not signed with Windows Authenticode. Windows may show an "Unknown
publisher" warning or a SmartScreen prompt. Download only from this repository's Releases page
and verify `SHA256SUMS.txt`.

## Download

[Download 1.1 Beta](https://github.com/TOBEATIAN/zhaoxi-releases/releases/tag/v1.1.0-beta.1) · [Release notes](RELEASE_NOTES_1.1_BETA.en.md)

- `Zhaoxi_1.1_Beta_x64-setup_unsigned.exe`: per-user installer with the WebView2 offline runtime;
- `Zhaoxi_1.1_Beta_portable_unsigned.zip`: portable package without PDB files;
- `SHA256SUMS.txt`: SHA-256 checksums for the release assets.

Do not download from third-party cloud drives, chat attachments, repackaging sites, or unofficial
mirrors. Export a JSON backup and keep an independent-drive backup before installing or upgrading.

## Main features

- Quick captures, three-minute starters, and active rest;
- A five-step deep review: facts, gap, causes, action, and closure;
- Outcome directions: below, met, and above expectation;
- Start, pause, resume, adjust scope, postpone, complete, and next-day verification for actions;
- Look-back, weekly and long-range views, rules, and monthly, quarterly, and yearly goals;
- JSON import and export, in-app snapshots, and automatic independent-drive backups;
- Locally generated Markdown review packs for a single review, weekly report, or period report;
- Simplified Chinese and English interface.

## Optional AI

AI is optional. Local capture needs no key. To use AI, choose a provider and model in Settings, then check the selected material before sending. The provider receives authorized content and may charge you. Review the draft and verify each task before confirming.

## Data and privacy

Reviews, captures, actions, rules, goals, and diagnostic information remain on your computer by
default and are not uploaded to a cloud. Automatic independent-drive backups are written only to
the folder you choose. JSON, Markdown, and diagnostic reports are exported only when you request
them.

## License summary

Zhaoxi 1.1 Beta is currently provided free of charge for personal, non-commercial use only.
Commercial use is not permitted during this Beta. You may not redistribute, sell, mirror, pass on,
or publish the installer, binaries, or modified versions to third parties. The
[Software License](LICENSE.en.md) controls.

## Documents

- [Software License](LICENSE.en.md) / [软件许可协议](LICENSE.md)
- [Privacy Notice](PRIVACY.en.md) / [隐私说明](PRIVACY.md)
- [User Guide](USER_GUIDE.en.md) / [用户指南](USER_GUIDE.md)
- [Known Limitations](KNOWN_LIMITATIONS.en.md) / [已知限制](KNOWN_LIMITATIONS.md)
- [Security Policy](SECURITY.en.md) / [安全问题报告](SECURITY.md)
- [1.1 Beta Release Notes](RELEASE_NOTES_1.1_BETA.en.md) / [发布说明](RELEASE_NOTES_1.1_BETA.md)
- [1.0 Beta Release Notes](RELEASE_NOTES_1.0_BETA.en.md) / [发布说明](RELEASE_NOTES_1.0_BETA.md)
- [Third-Party Notices](THIRD_PARTY_NOTICES.en.md) / [第三方组件声明](THIRD_PARTY_NOTICES.md)
- [Complete third-party package inventory](THIRD_PARTY_PACKAGES.md) (291 packages; license texts in `LICENSES/`)

## System requirements

- Windows 10/11 x64;
- the installer includes the WebView2 offline runtime;
- keep independent-drive backups on a drive other than the system drive and retain periodic manual
  JSON exports.

## Feedback and security

- Report functional or installation problems through this repository's Issues.
- Report security issues through GitHub private vulnerability reporting; do not disclose them in a
  public Issue.
- Before posting logs publicly, remove review content, actions, paths, usernames, tokens, and other
  personal information.
- Do not upload complete backup JSON files publicly.

The source repository remains private. This repository publishes only public binaries, user
documentation, licenses, and checksum files.
