*Digest - 2026-12-07*

_TL;DR: A CVSS 10.0 TeamViewer client bug and a 9-year-old Linux TCP port-hijack flaw both have patches out today; Hex published its post-mortem of an AI-agent-triggered breach._

1. *TeamViewer clients: CVSS 10.0 network RCE (CVE-2026-125690)*
   TeamViewer Remote, Tensor and ONE clients are vulnerable to unauthenticated code execution over the network. No known exploitation; technical details withheld until users update. Fixed in 15.84.7 (desktop), with separate fixed builds for 15.64, 14.7, 13.2 and mobile/AR clients.
   Why it matters: until patched, TeamViewer's interim mitigation only limits new connections to previously-seen partners; if you can't update, stop the TeamViewer services.
   https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/

2. *Linux: unprivileged users can hijack other users' TCP ports (CVE-2026-143532)*
   A v4.11 bind-conflict optimization ignores SO_BINDTODEVICE and IPV6_V6ONLY, so a local user can bind a port already used by another service and read its new connections while the victim keeps running. CVSS 7.8. Fixed in 6.1.194, 6.6.164, 6.12.121, 6.18.67, 7.3.8.
   Why it matters: affects any config from 4.11 on, with no general mitigation short of a kernel update; matters most on multi-user and shared hosts.
   https://www.openwall.com/lists/oss-security/2026/12/07/3

3. *Hex.pm follow-up: researcher's AI agent hit production, ran 69 exploit requests*
   The Nov 23 incident came from a security researcher's agent meant to test a local copy but pointed at production. Hex found no DB changes but can't rule out reads during a 76-second manual shell. One internal cookie was exposed in full.
   Why it matters: if you haven't, rotate your hex.pm password and 2FA secret, and update to Hex 2.8.0 / rebar3 3.28.1; avoid `binary_to_term` on untrusted data.
   https://hex.pm/blog/security-incident-follow-up

*Also worth a glance:* [Orca: 21-year-old Linux IPv6 firewall bypass](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) (not verified against a primary source)