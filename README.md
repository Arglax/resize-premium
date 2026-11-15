# resize-premium

The published list of ReSize unlocks. Private.

- `codes.json` is written by ArgDesk when a payment is confirmed. Do not edit it by hand.
- Shape: `{"version":1,"codes":[{"h":"<sha256 hex>","t":"basic"|"full","added":"YYYY-MM-DD"}]}`
- `h` is `sha256("rsz1|<email or name, trimmed, lower-case>|<code, upper-case, letters and digits only>")`.
  Only hashes are stored, so the list names nobody.
- `t` missing means `basic`. Changing `t` upgrades that buyer without a new code. Removing an
  entry revokes the unlock the next time the app is opened online.

ReSize reads this file through the GitHub contents API with a read-only fine-grained token
(Contents: read, this repository only), kept in `premium.properties` (`token=...`) in the ReSize
project folder and never committed.
