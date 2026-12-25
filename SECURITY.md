# Security Policy

## Threat surface

iam is a read-only consumer of mihi probes. It writes a fixed-shape
report to stdout and exits. iam does not spawn processes, open
network sockets, or write to the filesystem. The realistic threats:

- **mihi return-data abuse** — if mihi returns adversarially-large
  or malformed buffers (e.g., a probe parsed a hostile `/proc`
  file), iam's display formatter must still bound writes.
  *Enforced since v1.1.7*: every value column is capped at
  `IAM_VALUE_MAX` (256 bytes) inside `iam_copy_value`, so an
  over-long value truncates rather than costing a required line.
  Before v1.1.7 the write bounds held but the *line* did not — see
  F-003 in [`docs/audit/2026-08-23-v1.1.7-audit.md`](docs/audit/2026-08-23-v1.1.7-audit.md).
- **TTY escape injection** — if any mihi-returned string contains
  ANSI escape sequences (from a maliciously-crafted `/etc/os-release`,
  hostname, etc.), iam must sanitize before writing to stdout.
  *Enforced since v0.9.0* (F-001), extended at v1.1.7 to cover DEL
  (0x7F). C1 (0x80–0x9F) is deliberately not filtered: on a UTF-8
  terminal those bytes are multibyte continuation bytes, so filtering
  them would corrupt legitimate non-ASCII values without protecting
  against anything.

- **A mihi string without its NUL**: mihi ends every string it
  returns, and iam does not rely on that alone. *Since v1.3.0* a
  renderer looks for the end in the first 257 bytes of a value only
  (F-002). The search loads whole aligned 8-byte words, so up to 7
  bytes on either side of those can be loaded too. They are never
  used, and never in a page that the 257 bytes do not touch. Through
  v1.2.1 it was `strlen`, which goes on until it meets a NUL.

What the probes read, and one effect they have inside the AGNOS kernel
(the first GPU query makes it reserve and clear its two blit buffers),
is listed in
[mihi's SECURITY.md](https://github.com/MacCracken/mihi/blob/main/SECURITY.md).

iam's surface is small; most security work lives upstream in mihi.

## Reporting Vulnerabilities

Report vulnerabilities privately to **security@agnos.dev**. Do not
open public issues for security bugs.

We will acknowledge receipt within 48 hours and provide a timeline
for a fix.
