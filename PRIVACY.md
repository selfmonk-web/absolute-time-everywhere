# Privacy Policy — Absolute Time Everywhere (ATE)

**Effective date:** 2026-01-22

Absolute Time Everywhere (“ATE”) replaces relative timestamps (e.g., “2h ago”) with exact date & time on web pages.

## Summary

- **No backend.** ATE does not send data to any server.
- **No tracking.** ATE does not use analytics, telemetry, fingerprinting, or ads.
- **Local-only.** All processing happens inside your browser.

## Data Collection

ATE **does not collect** personal information, browsing history, or page contents.

## Data Storage

ATE stores a small set of preferences using Chrome’s extension storage:

- global enable/disable
- mode (Safe / Aggressive)
- date/time formatting preferences
- whether to show the original relative text in parentheses
- list of disabled domains (per-site toggle)

This information is stored only to make the extension function.

## Permissions Explanation

- `storage`: required to save settings.
- `<all_urls>` host permissions: required so the content script can run on pages and convert timestamps.

ATE does **not** read passwords, form contents, or private messages, and it does not transmit any data off-device.

## Contact

Support page:
- https://buymeacoffee.com/nightintel
