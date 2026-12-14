# Zhaoxi Privacy Notice

Version: 1.0 Beta (application version `1.0.0`)  
Updated: December 14, 2026

## Local-first

Zhaoxi stores reviews, captures, actions, rules, period goals, snapshots, settings, and diagnostic
information on your computer. Version 1.0 has no account, cloud sync, or automatic upload, and it
does not include built-in AI, BYOK keys, AI chat, or AI autofill.

## Where data is stored

- Primary data: IndexedDB in the local application-data directory.
- Fallback data: local localStorage when IndexedDB is temporarily unavailable.
- In-app snapshots: local IndexedDB.
- Automatic independent-drive backups: only the local folder you explicitly select.
- JSON and Markdown exports: only when you trigger them, saved where you choose in Windows Save As.
- Diagnostic reports: generated locally and never uploaded automatically.

## Network

The core review, action, look-back, weekly, long-range, rules, backup, and export features in 1.0
do not send user data. The application contains no AI API keys, Credential Manager AI credentials,
model-provider requests, or telemetry reporting.

Markdown review packs are generated locally. Whether to give such a file to an external AI service,
and how that service handles it, is your decision and is governed by that service's privacy terms.

The current Beta has no production online update source enabled. An update section in Settings
must not be understood as remote data synchronization.

## Diagnostic reports

You may explicitly export a local diagnostic JSON file. By default it contains only:

- application and schema versions;
- record counts and action-status counts;
- storage, migration, backup, and reminder status categories;
- integrity-error and reminder counts;
- the time, category, and error code of recent errors.

It excludes review body text, event titles, action titles, completion evidence, causes, rules,
goal text, and absolute backup paths by default.

## User control

Settings provides JSON export and import, snapshots, independent-drive backups, diagnostic reports,
and record deletion. A safe snapshot must be created successfully before deletion, restore, or
import. You can choose how many independent backups to retain and manually delete individual
in-app snapshots.

## Legacy compatibility

JSON imported from earlier experimental versions may contain historical fields such as `aiAudit`,
`aiInterview`, and `aiPatches`. Zhaoxi 1.0 does not display, execute, or invoke related features.
Those fields may be preserved unchanged for backup round trips and to avoid silent data loss.

## Known boundaries

- Data may be unrecoverable if local storage fails, application data is cleared, and no external
  backup exists.
- The security of independent backups and JSON exports depends on the location you choose and your
  operating-system permissions.
- The current 1.0 Beta installer is not signed with Windows Authenticode. A stable public release
  should complete code signing first.
