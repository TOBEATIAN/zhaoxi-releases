# Zhaoxi 1.1 Beta User Guide

Version: 1.1 Beta (application version `1.1.0-dev.12`)
Updated: December 27, 2026

## 1. Purpose

Zhaoxi is a local-first personal review tool for Windows. It turns one event from your day into:

> Facts → Gap → Controllable causes → Action for tomorrow → Verification with next-day evidence

It is intended for personal study, creative work, independent projects, and self-management. It
does not replace team collaboration, professional analysis, or medical, psychological, legal,
investment, security, or other professional advice.

## 2. Before you begin

- Windows 10/11 x64 is supported. The installer includes the WebView2 offline runtime.
- This is an unsigned 1.1 Beta. Windows may show an "Unknown publisher" warning or SmartScreen.
  Download only from the official GitHub Releases page and verify the SHA-256 checksum.
- Data remains on your computer by default and is not uploaded to a cloud.
- Without independent backups or manual exports, storage failure or cleanup of application data may
  cause irreversible loss.
- AI is optional. Local capture needs no key. To use AI, choose a provider and model in Settings, then check the selected material before sending. The provider receives authorized content and may charge you. Review the draft and verify each task before confirming.
- The Beta is currently free for personal, non-commercial use only. Commercial use and redistribution
  are not permitted. See the Software License.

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

Rules can be created from review causes or entered manually.

- **Save as candidate** prepares a rule for later testing.
- **Save and start trial** asks for supporting or contrary evidence in a due deep review.
- Changing the wording of a rule under trial or already verified returns it to candidate and clears
  its current verification counts.
- Changing only the context note does not reset verification.
- A rule with verification evidence cannot be hard-deleted; retire it to preserve its history.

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

The Beta is not Authenticode-signed. First verify the download source and `SHA256SUMS.txt`. If you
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

## 13. Current limitations

- No accounts, cloud sync, mobile app, collaboration, or cross-device recovery.
- Review attachments, audio, and image uploads are not implemented.
- Review AI suggestions before saving.
- This Beta is unsigned; automatic updates and automatic rollback are not enabled.
- Automated testing and internal acceptance do not replace real use. Beta issues may still exist.
