## Security research

Findings I reported that were acknowledged and fixed upstream. Each entry links to the
changelog line that ships the fix, so the claim can be checked without taking my word for it.

| Issue | Project | Status | Reference |
|---|---|---|---|
| SSRF filter bypass in the webhook target check: IPv4-mapped IPv6 forms such as `[::ffff:127.0.0.1]` passed validation on PHP builds before 8.3.16, so a webhook could reach loopback and internal ranges | Grav, `grav-plugin-api` | Fixed in 1.1.41 (2026-12-16), credited | [CHANGELOG entry](https://github.com/getgrav/grav-plugin-api/blob/1.1.41/CHANGELOG.md) |
