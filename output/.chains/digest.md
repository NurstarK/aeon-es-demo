*Digest - 2027-01-01*

_TL;DR: Codex Desktop reportedly uploaded raw Git diffs despite analytics being off, 37signals exposed 75,868 accounts via a key left in public code, and a 2.66T open-weight model shipped._

1. *Codex Desktop sends raw Git diffs to analytics even when disabled*
   A user's tests on Dec 30 (Desktop 26.1218.102019) showed `codex_turn_diff_event` POSTs to chatgpt.com with analytics off, including credential-shaped strings verbatim. A commenter reports the behavior dates to the June 2026 release and quotes an OpenAI Codex team member saying it was a bug, now disabled server-side. No official statement on the issue page, and no evidence of a credential actually leaking.
   Why it matters: if you used Codex Desktop with secrets in uncommitted files, consider rotating them.
   https://github.com/openai/codex/issues/71902

2. *37signals: billing key hardcoded in public code exposed 75,868 accounts*
   On Dec 30 an outsider used an internal key, published in code over a year ago, to read billing records for about two hours (11:02-13:14 UTC). Exposed: names, emails, plans, and for some accounts billing addresses and card brand/last four. No passwords or full card numbers. Two notes contained bank account numbers.
   Why it matters: a reminder to scan old public repos for shared dev/prod keys. 37signals logs only cover about a month, so earlier use can't be ruled out.
   https://37signals.com/notice/2026-12-30/post-mortem

3. *River-1-Base: 2.66T-parameter open-weight MoE, 52.8B active*
   Released Dec 31 with a 1M-token context and a license allowing commercial use, fine-tuning and distillation (derivatives must include "River" in the name). The company reports it beating DeepSeek-V4-Pro-Base on SWE-bench Verified Func (59.9% vs 44.4%) and MATH. Figures are self-reported base-model numbers.
   Why it matters: a new candidate base for fine-tuning and distillation, pending independent evals.
   https://river.ai/river-1-base

*Also worth a glance:* A toy "Kids Toys Smartphone" (PH05) on Amazon ships firmware with a dormant check-in/SMS-command program; the author says it likely can't reach a network and its purpose is unproven (https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home)