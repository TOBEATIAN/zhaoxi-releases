# Zhaoxi 1.1 Beta

Capture a thought during the day, review it in the evening, and give tomorrow's action a clear completion criterion. The entire workflow is available locally without AI.

[Download 1.1 Beta](https://github.com/TOBEATIAN/zhaoxi-releases/releases/tag/v1.1.0-beta.1) · [简体中文](RELEASE_NOTES_1.1_BETA.md)

Windows 10/11 x64 · In-app version `1.1.0-dev.12` · Data schema v3. This prerelease is unsigned. Windows may display an unknown publisher warning.

## Highlights

- Keep quick notes in your own words and select one for an evening review.
- Start a review or act on the current task from the top of the home screen. Open the task details for the full steps and completion criteria.
- Optionally connect your own AI provider to organize a note, discuss one event, or draft a review. Verify the draft before confirming completion.
- Improved handling of decisions about unfinished tasks. Fixes cover mixed-up tasks, questions mistaken for decisions, superseded decisions, and subjects omitted after a comma. Check ambiguous references manually.

## Download and upgrade

Back up your data to JSON, keep a separate copy, and close the previous version. Most users should choose `Zhaoxi_1.1_Beta_x64-setup_unsigned.exe`, which includes the offline WebView2 runtime. The portable ZIP requires WebView2 and may share local data with the installed app. Compare the output of `Get-FileHash -Algorithm SHA256 .\Zhaoxi_1.1_Beta_x64-setup_unsigned.exe` with `SHA256SUMS.txt`. GitHub's generated source archives contain public documentation and licensing materials only.

## Privacy and cost

Local capture needs no key. Check the destination and selected material before sending. AI requests send authorized content to your chosen provider and may incur charges. Windows Credential Manager stores the key locally. Optional session authorization lasts up to 30 minutes and still requires manual sends. Keep private entries, credentials and backups out of public reports.

[Privacy](PRIVACY.en.md) · [Known limitations](KNOWN_LIMITATIONS.en.md) · [License](LICENSE.en.md)
