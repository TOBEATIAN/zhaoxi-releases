# Zhaoxi Privacy Notice

Version: 1.1 Beta (application version `1.1.0-dev.12`)
Updated: December 27, 2026

## Local-first

Records, tasks, settings and drafts are stored locally by default. There is no account or automatic cloud sync.

## Where data is stored

- Primary data: IndexedDB in the local application-data directory.
- Fallback data: local localStorage when IndexedDB is temporarily unavailable.
- In-app snapshots: local IndexedDB.
- Automatic independent-drive backups: only the local folder you explicitly select.
- JSON and Markdown exports: only when you trigger them, saved where you choose in Windows Save As.
- Diagnostic reports: generated locally and never uploaded automatically.

## Network

AI is optional. Local capture needs no key. To use AI, choose a provider and model in Settings, then check the selected material before sending. The provider receives authorized content and may charge you. Review the draft and verify each task before confirming.

Windows Credential Manager stores your provider key locally. Testing a connection contacts the configured endpoint. During a review, you can opt into repeated manual sends within the same authorized scope for up to 30 minutes. Provider retention and fees depend on your provider. Keep exports private. A local MCP bridge can provide review data to connected tools. Only use tools you trust.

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
- The current 1.1 Beta installer is not signed with Windows Authenticode. A stable public release
  should complete code signing first.
