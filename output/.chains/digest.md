*Daily digest - 2026-12-18*

_TL;DR: A 1Password autofill side channel still leaks emails on default settings, Contabo customers are still getting answers a month after a breach, and Mistral shipped open-weight 5 Nano/Flash._

1. *1Password extension leaks name, email, partial card via autofill*
   Any page loaded while the vault is unlocked could rebuild saved values by measuring the inline autofill menu height, in about 15-30s. Card digits were fixed in 8.12.48.25 and names in 8.12.50.20. Emails still leak on default settings.
   Why it matters: update to 8.12.50.20+ and turn off "Show emails and usernames in autofill suggestions" (Settings > Autofill & save > Suggestions), the only email mitigation.
   https://www.terra.security/blog/1leak-1password-autofill-leak

2. *Contabo breach: customer says disclosure took ~33 days, object storage key dead*
   Per one customer's account, an intruder was inside from 13-14 Nov. Contabo cannot rule out access to his servers and mentions an unspecified "additional access path" found after the investigation was closed. His Object Storage key stopped working and his backups have been unreachable for 35 nights. The public incident page still says "Resolved".
   Why it matters: if you host on Contabo, rotate credentials and verify off-site backups now. Single-customer account, not confirmed by Contabo.
   https://chalmovsky.com/posts/contabo

3. *Mistral 5 Nano (95B/7B active) and Flash (422B/24B active) in preview, open weights*
   Weights on Hugging Face under a modified MIT license that is free unless you earn significant revenue from hosting them. API pricing is $0.105/$0.30 (Nano) and $0.21/$0.60 (Flash) per M tokens in/out. Mistral reports Flash at 40.4 on the Artificial Analysis Intelligence Index. All benchmarks are vendor-reported.
   Why it matters: cheap open-weight coding/cyber model option, but check the revenue clause before commercial hosting.
   https://mistral.ai/news/mistral-5/

*Also worth a glance:* Germany approves ISP IP-address retention (https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328) · Magnolia, a free post-quantum CA in Europe (https://blog.magnolia-ca.eu/hello/)