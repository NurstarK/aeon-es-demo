*Digest - 2026-12-28*

_TL;DR: Ansible Galaxy's production infrastructure was compromised and is offline, and OpenSSH 10.7 shipped a batch of security fixes. Quiet news day otherwise._

1. *Ansible Galaxy compromised via zero-day; registry offline*
   Lava says the attack happened Dec 7 and it found the compromise Dec 26. It reported the issue to Red Hat the same day. The Ansible Community team confirmed the incident today, and Galaxy stays offline during the investigation. Lava is withholding technical details while it coordinates disclosure.
   Why it matters: any collection pulled since Dec 7 (directly, or through CI, a mirror or a cache) is suspect, and version pinning alone doesn't prove the code is unchanged. Compare saved archive SHA-256 values against the values recorded at release approval. If you can't explain a mismatch, rotate the credentials your automation could reach.
   https://lava.security/blog/ansible-galaxy-compromise

2. *OpenSSH 10.7 released with many security fixes*
   It fixes a remotely exploitable client-side use-after-free in `ssh -O proxy` multiplexing when connecting to a hostile server. It also fixes Kerberos ticket-substitution and verification issues in sshd, several host-key check bypasses (`@revoked`, `CheckHostIP`), and an RSA/SHA-1 bypass of `PubkeyAcceptedAlgorithms`. `ssh-keygen` now defaults to ECDSA P-384, and post-quantum hybrid signatures are preferred by default.
   Why it matters: upgrade soon if you use ControlMaster proxy mode or Kerberos. Check for breakage first: old ControlPath sockets won't match, and a failing `KnownHostsCommand` is now fatal.
   https://www.openssh.org/releasenotes.html

*Also worth a glance:* Mistral AI reportedly disclosed a breach and asked Vibe Sandbox users to rotate credentials (from the [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/) headline only; the page returned 403, so details are unverified) · Linux man-pages are no longer maintained due to lack of funding (per an [LWN mailing-list post](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) that was not readable, so this is unverified)

_Thin day: two items cleared the bar._