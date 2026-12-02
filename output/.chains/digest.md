*Digest - 2026-12-02*

_TL;DR: Amazon released an open-weights coding model and Astral shipped ty 1.0; quiet day otherwise._

1. *Amazon Ergo: open-weights agentic coding model*
   Amazon Frontier Model Research published Ergo on Dec 1. It claims first place among U.S. open-weights models on all seven coding benchmarks it reports (e.g. Terminal-Bench 4.0 46.2%, FrontierSWE v2 31.5%). On Amazon's own AI SWE benchmark it runs ~50% faster and ~10% cheaper per task ($1.41) than Kimi K3.1 Pro, though Kimi leads on DeepSWE (77.9 vs 74.2). Benchmarks are vendor-reported.
   Why it matters: a self-hostable option for agent and coding workloads. The page names no license, parameter count or download location, so check terms before building on it.
   https://www.aboutamazon.com/amazon-ergo

2. *ty 1.0: Astral's Python type checker is production-ready*
   Astral declares ty stable for all users. On the typing conformance suite, false positives fell from 224 to 14 and false negatives from 405 to 13. It was the fastest checker on 16 of 18 ecosystem projects. `--add-ignore` and diagnostic baselines ease migration.
   Why it matters: if mypy or pyright is slow in your CI, ty can be trialed now, and baselines let CI flag only new errors.
   https://astral.sh/blog/ty-1.0

*Also worth a glance:* NSA reportedly advises an immediate post-quantum cryptography transition (HN front page; the NSA page returned 403 and I could not verify the wording or any deadlines) · [Cryptopocalypse](https://www.argmin.net/p/cryptopocalypse) (essay on the quantum-crypto debate, not read)

_Quiet news day; only 2 items cleared the bar._