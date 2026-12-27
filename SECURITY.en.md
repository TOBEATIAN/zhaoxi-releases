# Zhaoxi Security Policy

## Supported version

The current 1.1 Beta (application version `1.1.0-dev.12`, unsigned prerelease). Earlier experimental
versions are not supported.

## Private reporting

Report security issues privately through this repository's GitHub **Security → Report a
vulnerability** form. Do not open a public Issue first. If that form is temporarily unavailable,
contact the publisher's GitHub account `@TOBEATIAN` and ask only for a private channel; do not post
vulnerability details or user data in a public message.

Useful reports include:

- integrity, download, path, or verification bypasses in installation or updates;
- vulnerabilities that read, modify, or delete local data;
- remote command execution, arbitrary file writes, or privilege escalation;
- bypasses of CSP, filename validation, or export path boundaries;
- replaced release assets, supply-chain anomalies, or verifiable malicious builds.

Include the affected version, installer SHA-256, Windows version, minimal reproduction steps, and
impact. Do not include real reviews, backups, usernames, device names, access tokens, or other
secrets.

## Do not post publicly

- Complete reviews, captures, actions, rules, or goals;
- backup paths, Windows usernames, or device names;
- complete backup JSON files;
- API keys, tokens, private keys, or other credentials.

## What to expect

The Publisher will first acknowledge receipt and assess impact, then decide on a fix and disclosure
timeline. This is a free Beta maintained by an individual; no fixed response time or bug bounty is
promised. Please allow reasonable coordinated-disclosure time before publishing details.
