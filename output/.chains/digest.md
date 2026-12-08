*Digest - 2026-12-08*

_TL;DR: HashiCorp is freezing releases after a CI compromise, and Cloudflare is raising R2 storage prices 23% from January._

1. *HashiCorp investigating CI compromise, releases paused*
   On Dec 5 HashiCorp detected malicious activity in its CI systems and is checking whether build, signing and distribution credentials were accessed. It has found no evidence that published releases were tampered with, and it is rotating credentials and restricting new releases.
   Why it matters: pin Terraform and provider versions with lock files, skip automated upgrades until signing keys are rotated, and check logs against the published IOCs.
   https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844

2. *Cloudflare raises R2 Standard storage to $0.0185/GB-month*
   The price rises from $0.015. It applies to new pay-as-you-go accounts from Jan 1, 2027. Existing pay-as-you-go accounts keep the old rate until Mar 15, 2027, and contract customers keep it until renewal. Egress stays free.
   Why it matters: about 23% more on storage bills, with a dated window to budget for it.
   https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/

*Also worth a glance:* Australia Post reports a breach exposing data on about 5M customers (single secondary report, not verified) · [Nano Banana 3 from Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

_Quiet news day: only two items cleared the bar._