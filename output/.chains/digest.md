*Digest - 2026-12-23*

_TL;DR: Anthropic dropped guaranteed schema-valid JSON on Claude 5.6+ and bills failed responses; GLM-5.4 weights landed; Cloudflare quietly removed a "we don't train LLMs" line._

1. *Claude 5.6+ no longer guarantees schema-valid JSON, and failures are billed*
   Anthropic's Structured Outputs docs now warn output may not match your schema on Claude 5.6 and later. The API returns success with a `schema_enforcement_failed` flag, SDKs don't auto-retry, and failed (even batch "succeeded") responses are charged. Hidden pre-JSON tokens count toward max_tokens; Anthropic suggests roughly doubling it. Claude 5.5, Fable 5.2 and Mythos Preview are unaffected, and no silent rerouting happens without opt-in.
   Why it matters: pipelines moving to 5.6 need their own validation and retry, and a bigger max_tokens budget, or they will pay for broken output.
   https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html

2. *Z.ai publishes GLM-5.4 weights (754B, Loop Transformer)*
   The model card claims a first flagship on a Loop Transformer architecture, with quality comparable to 2T-3T-parameter models. It supports SGLang, vLLM and Transformers. The license is listed only as "other" and the card has no benchmarks, so the capability claim is the developers' own.
   Why it matters: another large open-weights option for self-hosting, but check the license terms first.
   https://huggingface.co/zai-org/GLM-5.4

*Also worth a glance:* Cloudflare's Responsible AI page dropped its "we do not train LLMs ourselves" sentence between Dec 8 and Dec 15 archive snapshots; the replacement wording and what is trained on customer data are unconfirmed ([HN](https://news.ycombinator.com/item?id=51016411)) · Moonshot and OpenWrt items from yesterday not repeated.

_Thin day: two items cleared the bar._