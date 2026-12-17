*digest - 2026-12-17*

_TL;DR: Redis confirmed a GitHub-token supply-chain breach and rotated its package signing keys, while a kTLS flaw gives local root on every kernel since 4.20._

1. *Redis breach: malicious GitHub workflows, APT/RPM signing key replaced*
   Attackers used compromised GitHub tokens on Dec 14 to push malicious workflows into Redis repos (9 public) and took 8.4 MB of backups from 26 entry-tier customer databases. Redis found no confirmed tampering of packages or images, but replaced the signing key and re-signed APT/RPM metadata.
   Why it matters: if you install from packages.redis.io, swap in the new key before your next install or update; review anything installed since Dec 14.
   https://redis.io/blog/security-incident-redis-development-systems-122026/

2. *"Dirty Wrap" (CVE-2026-145930): Linux kTLS local root, kernels since v4.20*
   Unprivileged users can overwrite page cache of read-only files and reach root; exploit confirmed on six major distros, and container-to-host escalation is possible. Stable fixes shipped Dec 14 (6.1.195, 6.6.165, 6.12.122, 6.18.68, 7.3.9).
   Why it matters: until patched, run `install tls /bin/false` in modprobe.d and unload the module (blacklisting alone is not enough). Ubuntu 22.04/24.04 load it by default.
   https://seclists.org/oss-sec/2026/q4/1214

3. *PHP critical-rated security release, Dec 17*
   PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1 shipped in the regular cycle with issues rated critical, though per the announcement they need non-default or uncommon setups.
   Why it matters: patch on your normal cadence; check your config against the advisory.
   https://www.php.net/archive/2026.php

*Also worth a glance:* PgBouncer 1.26.2 fixes 10 CVEs ([changelog](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)) · iOS app camera access despite "Don't Allow", CVE-2026-86990 ([writeup](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/))