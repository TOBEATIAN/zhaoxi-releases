# Upgrade and recovery

1. From Windows 1.1 Beta, export JSON and keep an independent backup. Exit the old app and install under the same account. Verify your latest review, pending actions and goals. Do not reimport when records already appear.
2. Android QA and public builds use separate profiles. In QA, open Settings → Data and backup and export an encrypted file. Use at least 12 characters and store the passphrase separately. In the new app, select Migrate from backup and unlock it. Verify counts and dates. Confirming replaces existing data. Keep QA until you have reopened the new app and checked records. Configure model credentials separately.
3. After a failed upgrade, keep a separate copy of the current state and close the app. If necessary, reinstall the prior build and restore a backup exported by that build. Do not load newer data into an old app. Keep the newer copy for when you upgrade again.
4. GitHub checks are optional. Review file hashes and installation prompts. Read the [walkthrough](RELEASE_NOTES_1.2.en.md) for examples and sync instructions.


## Windows reference

The following sections describe Windows. Mobile file management and reminders depend on the phone. See the transfer steps above.

## 3. First use

1. Start Zhaoxi and complete onboarding.
2. Review language, theme, reminders, and close behavior in Settings.
3. Choose an independent backup folder, preferably not the only copy on the system drive.
4. Return to Today and choose a three-minute starter, a quick capture, or a full review.

A starter creates a minimal action that can be started, paused, completed, and supported by
evidence. It does not count as a deep review or enter the deep-review completion rate.

If the computer sleeps, locks, or is left for a long time during action timing, Zhaoxi asks whether
to keep or exclude the inactive interval. Excluding it does not rewrite the original timestamps and
can be undone from the action window.

## 4. Complete a deep review

1. **Facts**: record time, action, result, and verifiable evidence.
2. **Gap**: state what was actually missing between the result and expectation.
3. **Causes**: distinguish surface, process, and system causes; use 5 Whys when helpful.
4. **Action**: define the date, start time, trigger, first step, and completion evidence.
5. **Closure**: check that the action contract is executable, then confirm closing the day.

Captures are for quick preservation and do not enter completion rates, weekly reports, tracked time,
or rule evidence. A three-minute starter creates a verifiable minimal action but is still not a
deep review.

## 5. Execute and verify actions

- **Start** begins timing. You can pause, resume, reduce scope, or postpone.
- **Verify** settles an action using actual evidence, not a subjective feeling of completion.
- Minimal actions from three-minute starters use the same execution and verification rules, but do
  not enter deep-review coverage or weekly action-completion rates.
- An action delegated to another person or external tool requires a real deliverable that you
  inspect and mark accepted, reworked, or cancelled.
- Work that has not passed your inspection does not count as complete or increase goal progress.
- Reaching the planned start time today only makes an action "ready"; it becomes overdue after the
  planned date has passed.

## 6. Rules

Review a trial after seven days. Evidence from two dates alone does not confirm a rule. Review counterexamples and the latest experiment, then record your decision.

## 7. Look-back, weekly view, and long-range view

- **Look-back** shows past records, event evidence, causes, actions, and verification results.
- **Weekly view** leads with one insight, one suggested action, and an evidence link; expand the full
  week when needed.
- Similar causes can be merged manually in the weekly view. Original wording and evidence remain,
  and a merge can be split again.
- **Long-range view** maintains long-term directions and monthly, quarterly, and yearly goals with
  evidence progress.

Weekly and period reports can be exported as Markdown from their pages.

## 8. Export for external AI

For external review, explicitly
export a Markdown file:

- **Settings → Data & Backup → Download AI review guide**: a generic prompt with no user data.
- **Look-back detail → Export AI review pack**: a complete single-file Markdown pack for that review.
- **Weekly or long-range view → Export for AI**: a pack for the selected week or period.

A pack contains the fixed review instructions, the data in the selected scope, and a structured
appendix. It is generated locally and never sent or uploaded by Zhaoxi. Whether to give it to an
external AI service, and which service, is entirely your choice.

External AI output is review material only. It cannot confirm facts for you, close a review,
complete an action, verify a rule, or advance a goal.

## 9. Backup, import, and export

- After you choose an independent folder, each save on Windows desktop merges the data into a JSON
  backup.
- Today shows continuous backup health; open Data & Backup if it is unset, stale, invalid, or failed.
- With real records but no backup yet, Today can guide you to choose a folder on another drive and
  perform the first write and read-back verification.
- After writing, Zhaoxi reads back, parses, and computes the backup SHA-256.
- A safety snapshot is created before deletion, restore, or import.
- JSON backups, snapshots, reports, and diagnostics use the Windows native Save As dialog.
- Cancelling the native dialog writes no file and reports no false success.
- Import first previews the source version, record counts, date range, and structural checks before
  you confirm replacement.

Recommended minimum:

- an automatic backup folder on an independent drive;
- a manual JSON export each week;
- an extra backup before important changes, upgrades, or reinstalls.

## 10. Reminders, tray, and exit

- Action and daily review reminders are scheduled in the Windows background.
- Closing the main window exits the application completely. It does not prompt to save or wait for
  backups.
- To retain an action timer until next launch, pause it in the action window first. Directly closing
  may end the active interval.
- Tray exit and Settings exit also quit completely. The tray is mainly for background startup and
  reminders.
- Background reminders stop after Zhaoxi completely exits.

## 11. Language, theme, and density

- The current interface supports Simplified Chinese and English.
- Themes include warm paper, dark ink, and follow system.
- Density includes comfortable and compact.
- Motion can follow system, be reduced, or remain enabled.
- Changing the interface language does not rewrite review, action, goal, or rule text you entered.

## 12. FAQ

### Windows shows an unknown publisher or SmartScreen

The Windows 1.2.0 build is not Authenticode-signed. First verify the download source and `SHA256SUMS.txt`. If you
do not accept the risk of unsigned software, do not install it and wait for a signed release.

### Saving fails

Check free disk space, permissions on the application-data directory, and storage availability.
The interface keeps a retryable state. Retry after recovery or export JSON.

### Import is rejected

Check that the file is under 64 MB, does not come from a newer app version, and has a schema
compatible with this version.

### Independent backup is missing

Open **Settings → Data & Backup**, confirm the folder is still accessible, and use "Verify all
backups" to inspect health.

### A reminder did not appear

Check Windows notification permission, the Zhaoxi tray process, and the reminder time. Background
reminders stop after Zhaoxi exits completely.

### Before uninstalling

Export JSON and verify the independent-drive backup is readable. Uninstalling the program is not a
backup. Keep a recoverable JSON file before reinstalling.
