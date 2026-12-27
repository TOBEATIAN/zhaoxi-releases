# Zhaoxi 1.1 Beta Known Limitations

Version: 1.1 Beta (application version `1.1.0-dev.12`)
Updated: December 27, 2026

## Release status

- This is an unsigned 1.1 Beta prerelease, not a stable release.
- The installer is not signed with Windows Authenticode. Windows may display an "Unknown
  publisher" warning or a SmartScreen prompt.
- Updates are installed by manual download. There is no production HTTPS automatic update, no
  production update public key, and no automatic rollback installer.
- Do not keep important data only in the Beta. Export JSON and retain an independent-drive backup
  before upgrading or reinstalling.

## Product scope

- Windows 10/11 x64 is the currently supported platform.
- No accounts, cloud sync, collaboration, mobile app, or cross-device recovery.
- AI can misread context, numbers and task references. Verify suggestions before saving.
- Review attachments, audio evidence, and image evidence are not implemented.
- The interface is available only in Simplified Chinese and English.

## External AI review packs

- A single review, weekly report, or period report can be exported as a Markdown review pack.
- The file is generated locally and is never sent or uploaded by Zhaoxi.
- You decide whether to give it to external AI. Zhaoxi does not control the external service's data
  handling or the accuracy of its output.
- External AI output does not replace your confirmation of facts, actions, rules, and goals.

## Data and recovery

- Without independent-drive backups or manual exports, storage failure or cleanup of the application
  data directory may cause irreversible data loss.
- Deletion, restore, and import rely on safety snapshots. A destructive operation is cancelled if a
  snapshot cannot be created.
- Legacy data may contain historical AI fields. Version 1.0 preserves them for compatibility but
  does not enable related features.
- Cross-device use, collaboration, and cloud recovery are outside 1.1.

## Verification boundaries

- Automated tests do not replace real desktop use by real users.
- Input methods, reminder timing, backup paths, or real-content display issues may still be found
  during Beta use.
- External AI review quality depends on the service you choose and the content you provide.
