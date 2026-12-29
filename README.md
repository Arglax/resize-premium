# resize-premium

The published list of ReSize unlocks (public, SHA-256 hashes only).

- `codes.json` is written by ArgDesk when a payment is confirmed. Do not edit it by hand.
- Shape: `{"version":1,"codes":[{"h":"<sha256 hex>","t":"month"|"full"|"premium","added":"YYYY-MM-DD"}]}`
- `h` is `sha256("rsz1|<email or name, trimmed, lower-case>|<code, upper-case, letters and digits only>")`
  or `sha256("rsz2|<deviceId>|<code, upper-case, letters and digits only>")`.
  Only hashes are stored, so the list names nobody.
- Changing `t` upgrades that buyer without a new code. Removing an entry revokes the unlock
  the next time the app is opened online.

ReSize reads this file directly from GitHub (`raw.githubusercontent.com` with GitHub Contents API fallback)
with no expiring token required.
