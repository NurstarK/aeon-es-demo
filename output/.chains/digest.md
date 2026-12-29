*Digest - 2026-12-29*

_TL;DR: Google disclosed a Dec 24-25 theft of Gemini 4 model code from a test environment, and a researcher published fast MD5+SHA-1 collisions._

1. *Google: attacker copied code of Gemini 4 Hydrogen and Carbon from a test environment*
   Intruder used a vulnerability plus an employee credential in a standalone cloud testing environment on Dec 24-25. Google reports no sign of model tampering, insider involvement, or access to customer or training data, and says it has blocked access and is working with law enforcement.
   Why it matters: model-weight/code theft from non-production environments is now a confirmed attack path; audit credential scope on your own test and eval environments.
   https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/

2. *First MD5+SHA-1 and MD5+SHA-0 collisions published (self-reported)*
   Extends the existing SHAttered PDFs to also collide under MD5 in under 20s on 16 cores; 1,024-way MD5+SHA-0 multicollision in the repo. Not independently reviewed yet.
   Why it matters: concatenated-hash combiners (e.g. MD5||SHA-1 as in TLS 1.0/1.1) no longer give the assumed collision resistance. Live TLS sessions are not directly at risk (nonces, deprecated protocol), but any legacy dual-hash integrity check is.
   https://github.com/kpdyer/dualcoll

3. *Sony PlayStation privacy policy now allows AI training on personal data, no opt-out*
   Policy v10 took effect Sep 29 but emails only went out in late December. Covers voice/text chat, support call recordings, and gameplay recordings; continued use counts as consent.
   Why it matters: EU/UK users may have grounds to challenge the delayed notice; no dedicated AI opt-out exists.
   https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html

*Also worth a glance:* HN reports Anthropic removed a Claude "umber finch" device-scanner module (unverified, Verge fetch blocked): https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner · SBCL 2.7.0 released: https://sbcl.org/news.html#2.7.0