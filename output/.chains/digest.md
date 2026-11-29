ℹ️ Digest 2026-11-29

*Digest - 2026-11-29*

_TL;DR: Google's Antigravity CLI quietly bills custom agents at ~4x quota, and two security stories from last week are still circulating on HN. Quiet news day._

1. *Antigravity CLI: custom agents burn ~4x quota per token (v1.5.17)*
   A user measured 4.00x Gemini 5-hour/weekly quota burn for `agy acp --agent <custom>` vs 1.5.16. A maintainer closed the issue on Nov 27 as "intentional, not a regression"; custom-agent conversations (including subagents) are billed at a higher rate. One tester on 1.5.20 with an Enterprise project saw no difference.
   Why it matters: if you run custom agents headless, limits drain faster; the workaround is running without `--agent` and putting instructions in `AGENTS.md`/`GEMINI.md` or skills.
   https://github.com/google-antigravity/antigravity-cli/issues/1890

2. *~2B credentials found in an unsecured database*
   Researcher Jeremiah Fowler found about 2 billion records (emails, passwords, some browser cookies and session tokens) in an unprotected, unencrypted database. Access was restricted several days after he reported it to the host; the owner is unidentified. Published Nov 24, so older than usual; kept because it is still being discussed.
   Why it matters: stolen session tokens survive password changes, so revoke active sessions and enable MFA, not just rotate passwords.
   https://www.expressvpn.com/research/2billion-credentials-exposed

3. *TrojanMaxxing: LLM agents backdoor VLMs by editing weights, no training*
   An arXiv preprint (Nov 20, not peer reviewed) reports 93-100% attack success on content moderation and 78-100% on OCR with clean accuracy preserved, using agents to edit weights and design a visual trigger.
   Why it matters: third-party VLM weights used for moderation or OCR now need provenance checks, per the authors' claim.
   https://arxiv.org/abs/2611.27425

*Also worth a glance:* Nearly-2B-credential and quota threads are the HN front-page security items today; xAI X signal was unavailable this run.