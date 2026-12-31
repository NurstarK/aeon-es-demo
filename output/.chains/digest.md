*Digest - 2026-12-31*

_TL;DR: Quiet New Year's Eve; the one dated action is P-256 CA deprecation, and Claude Desktop telemetry drew scrutiny. Thin day._

1. *P-256 CA certs: AWS ACM rejects renewals Jan 6, browsers Mar 15*
   Feisty Duck's newsletter lists the cutoffs: Chrome/Edge/Firefox/Apple reject chains with any P-256 CA key from Mar 15, 2027, Windows rejects P-256 roots Feb 23, and NIST plus five agencies named DSA, deprecated DH groups and pairing-based crypto as vulnerable on Dec 30. Let's Encrypt plans 64-day certs in Feb.
   Why it matters: ACME automation that still requests P-256 chains breaks in six days on AWS ACM. Check your chain and move to P-384 with X25519MLKEM768 first in TLS key exchange.
   https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256

2. *Claude Desktop (macOS) reportedly sends chat titles to Sift via CNAME-cloaked host*
   A researcher's repo with raw Chromium cache files says `s-cdn.anthropic.com` forwards to Sift's `hexagon-cdn.com`. The beacon carries plaintext chat titles, a chat URL with account UUID and about 75 device fingerprint parameters. Message bodies are not in it. Tom's Hardware covers it, claiming no enterprise exemption. Anthropic lists Sift as a fraud-detection subprocessor. No vendor response found, and the evidence is self-reported (captures dated Sep and Nov).
   Why it matters: Chat titles can hold sensitive content, so enterprise users should review the subprocessor terms. You can check your own cache at `~/Library/Application Support/Claude/Cache/Cache_Data`.
   https://github.com/DavidBellamy/claude-sift-beacon-evidence

*Also worth a glance:* ChatGPT Desktop allegedly uploads local code with training/analytics off (mooth.ai, 403 on fetch, unverified) https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass · ARTEX, an AI-driven attack tool, with ATT&CK-mapped defenses (single-source page, updated today) https://stopartex.com/ttps