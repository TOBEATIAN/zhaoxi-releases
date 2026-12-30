# Privacy in Zhaoxi 1.2

Records stay in the current device profile by default. No account is needed. Clearing app data or uninstalling can remove records. Keep separate backups. Plain JSON is readable. Protect encrypted files and their passphrases separately.

LAN pairing exchanges selected records with a computer you choose. Rule evidence can include personal information. Protect the pairing code and unpair when no longer needed. Deletion operations, drafts, API settings and credentials are not synced.

If you use AI review, selected content goes to the model service configured on this device. Check the endpoint and costs before sending. External tools on Windows also need your review before you grant access.

Manual and optional daily update checks contact the public GitHub release API. These requests contain no journal data or API keys. GitHub receives normal network metadata such as IP address and client identifier. The system browser handles downloads.


## On-device storage

The app uses IndexedDB for records and snapshots, with localStorage as a fallback for failed writes. Windows backups use the directory you select. Android file transfers use the system picker. Local snapshots may be lost with the device.

## Diagnostic reports

You may explicitly export a local diagnostic JSON file. By default it contains only:

- application and schema versions;
- record counts and action-status counts;
- storage, migration, backup, and reminder status categories;
- integrity-error and reminder counts;
- the time, category, and error code of recent errors.

It excludes review body text, event titles, action titles, completion evidence, causes, rules,
goal text, and absolute backup paths by default.
