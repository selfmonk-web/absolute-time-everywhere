Absolute Time Everywhere (ATE)
=============================

What it does
------------
Many websites show relative time like:
  - "2h ago"
  - "yesterday"
  - "last week"

ATE replaces those with exact absolute timestamps (date + time) in your local timezone.

Modes
-----
1) Safe (recommended)
   Converts only when the website provides a machine-readable timestamp.

2) Aggressive
   If no machine-readable timestamp is found, ATE tries to interpret English relative text
   like "3 hours ago" or "yesterday" by calculating a date from your current time.

Why it may not work on some pages
---------------------------------
- Some sites render relative time as plain text without providing a real timestamp.
- Canvas / images: if the timestamp is drawn, it can't be changed.
- Closed Shadow DOM: content scripts can't always access that content.
- Some embedded cross-origin frames can restrict access.
- Aggressive mode makes best-effort guesses and may be off.

Support
-------
Buy me a coffee: https://buymeacoffee.com/nightintel
