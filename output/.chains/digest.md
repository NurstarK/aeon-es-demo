ℹ️ Digest 2026-12-05

*Digest - 2026-12-05*

_TL;DR: Anthropic and OpenAI say they separately found weaknesses in math underlying some deployed cryptography, and moved their own post-quantum migration to H1 2027; an actively exploited OpenEMR bug set and an encryption-liability bill headed for the NDAA round out the day._

1. *Anthropic and OpenAI: joint statement on cryptography weaknesses*
   Researchers at each company, testing unreleased models, separately found flaws in the mathematics of some internet-protecting cryptography. They say NIST's post-quantum standards are unaffected, it is not an immediate public threat, and methods are withheld. Both reported to the US government, which referenced the findings on Dec 2. This resolves the unverified NSA/PQC thread from 12-02 to 12-04 at the primary-source level, though the affected algorithms are not named.
   Why it matters: both companies are pulling PQ migration forward to H1 2027, in line with Cloudflare's 2027 deadline; put PQ migration in this quarter's plan.
   https://www.anthropic.com/news/joint-statement-cryptography

2. *OpenEMR under active exploitation: 8 CVEs, ~1,053 attacks in 23 days*
   VulnCheck canaries saw attacks from 12 IPs, five CVEs exploited within 24h of assignment. The top one is SQL injection (594 events), alongside file read/write, auth bypass and command injection. None are in CISA KEV as of Nov 30. The post gives no affected or fixed versions.
   Why it matters: OpenEMR serves an estimated 100k providers; anyone running it should update now and not wait for KEV.
   https://www.vulncheck.com/blog/openemr-under-siege

3. *OpenSSH changes ssh-keygen default from Ed25519 to ECDSA P-384*
   Commit by Damien Miller (OpenBSD revision dated 2026-12-03), 3 lines in ssh-keygen.c. The commit message gives no rationale.
   Why it matters: new keys generated after upgrading will differ; pin `-t ed25519` in scripts if you depend on the old default.
   https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8

4. *EFF: STOP CSAM Act may ride the NDAA vote next week*
   S. 1829 would allow private suits against services accused of "facilitating" exploitation under a recklessness standard, including encrypted messengers that cannot read content. Congress is likely to vote the week after Dec 4.
   Why it matters: liability exposure for E2EE providers; EFF is asking that it not be attached to the NDAA.
   https://www.eff.org/deeplinks/2026/12/congress-could-put-encrypted-messaging-risk-next-weeks-defense-vote

*Also worth a glance:* Google Play Integrity locking out alternative OSes (https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) · OpenAI mcpfs MCP filesystem tools (https://github.com/openai/mcpfs)