# Zhaoxi 1.0 Beta Release Notes

Release tag: `v1.0.0-beta.1`  
In-app version: `1.0.0`  
Data contract: schema v3  
Release date: December 14, 2026  
Channel: GitHub prerelease (Pre-release), unsigned

## Important

This is the first public Beta of Zhaoxi 1.0, not a signed stable release. Neither the installer nor
the executable is signed with Windows Authenticode. Windows may display an "Unknown publisher"
warning or a SmartScreen prompt.

The in-app About page and installation metadata still show `1.0.0` because real backups already
record `appVersion = 1.0.0`. The GitHub release tag uses `v1.0.0-beta.1` to identify the unsigned
Beta channel. Do not mistake the in-app version for a stable release.

## Included

- Quick captures, three-minute starters, active rest, and five-step deep review;
- Outcome directions: below, met, and above expectation;
- Start, pause, resume, adjust scope, postpone, complete, and next-day verification for actions;
- Look-back, weekly and long-range views, rules, and monthly, quarterly, and yearly goals;
- Cause matrix, 5 Whys, GRAI audit, and local evidence checks;
- Local storage, snapshots, JSON import and export, and schema v1/v2/v3 compatibility;
- Windows independent-drive automatic backup, native Save As, notifications, tray, and single instance;
- Simplified Chinese and English;
- Locally generated Markdown review packs for single reviews, weekly reports, and period reports.

## Not included

- Built-in AI review companion, BYOK, API keys, model-provider requests, or AI autofill;
- MCP, Codex Skills, or cross-agent integration;
- Accounts, cloud sync, mobile apps, or collaboration;
- Production HTTPS automatic updates, automatic rollback, or code signing.

"Export for external AI" generates Markdown locally. Zhaoxi does not send or upload the file.

## Download assets

| File | Size | SHA-256 |
|---|---:|---|
| `Zhaoxi_1.0_Beta_x64-setup_unsigned.exe` | 302,098,235 bytes | `5D7BC6C164415D95AF08FBEDE1865B25EC224E338702C88C9067A11081B363DC` |
| `Zhaoxi_1.0_Beta_portable_unsigned.zip` | 5,005,717 bytes | `6795BC73802BB33181CA74941A1EF1ED6811764AFA96CD79FC14D8529EEDE150` |
| `Zhaoxi_1.0_Beta_LICENSES.zip` | 304,543 bytes | `3309E30C0D7C87391CA619739D0C0565938D7CECD04890FF471A01F313F4B58B` |

`SHA256SUMS.txt` is provided with the release. The license ZIP collects the bilingual EULA,
third-party notices, complete package inventory, and original texts under `LICENSES/` for offline
review. Download only from this repository's Releases. Do not use third-party mirrors, cloud-drive
copies, or repackaged files.

## Installation

1. Download the Beta installer and `SHA256SUMS.txt`.
2. Verify the installer SHA-256.
3. Run the installer for a per-user installation.
4. On first launch, configure an independent-drive backup folder before recording real data.

The installer includes the WebView2 offline runtime. Alternatively, extract the portable ZIP and
run its `zhaoxi.exe`. The portable package also contains the final bilingual documentation,
third-party inventory, and license texts under `LICENSES/`.

## Verification

```powershell
Get-FileHash -Algorithm SHA256 '.\Zhaoxi_1.0_Beta_x64-setup_unsigned.exe'
```

The result must exactly match `SHA256SUMS.txt`. Do not judge authenticity from a filename or the
appearance of the interface.

## Data and upgrades

- The app continues to use schema v3 and can read compatible existing data from alpha.20, the
  alpha.21 feature boundary, and alpha.28.
- Historical AI fields are preserved for compatibility, but 1.0 does not expose an entry point,
  execute requests, or autofill from them.
- A safety snapshot must succeed before import, restore, or deletion. Export JSON separately before
  upgrading or reinstalling.
- The Beta may still contain defects. Do not make it, or a single disk, the only copy of important
  data.

## Known limitations

- Windows 10/11 x64 only.
- This Beta is unsigned and updated by manual download.
- No attachments, audio or image evidence, accounts, cloud sync, mobile app, or collaboration.
- See the User Guide, Privacy Notice, Known Limitations, and Software License for complete details.

## License and privacy

The Beta is currently free for personal, non-commercial use only. Commercial use and redistribution
to third parties are not permitted at this time. Read the [Software License](LICENSE.en.md) and
[Privacy Notice](PRIVACY.en.md), and the [Third-Party Notices](THIRD_PARTY_NOTICES.en.md). The
inventory covers 291 packages, with license texts under `LICENSES/` and the complete package mapping
in [THIRD_PARTY_PACKAGES.md](THIRD_PARTY_PACKAGES.md). If the Chinese and English release notes
differ, the applicable formal license and mandatory law control.
