*Digest - 2026-12-04*

_TL;DR: Quiet news day: one verified WebPKI post-mortem, plus two minor items. Thin digest, nothing padded._

1. *eMudhra CA issuing keys were trivially small (one was the value 4)*
   Several eMudhra intermediate certificates used p384r1 ECDSA keys with one-byte private values, so anyone could derive them and mint browser-trusted certificates. Chrome's CRLSet had already blocked the intermediates in October; Hanno Böck's Dec 3 write-up explains why his badkeys tool missed it and adds 1-byte key checks to its blocklist.
   Why it matters: if you run key/cert linting (badkeys, paranoid_crypto), update it to catch tiny private keys.
   https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html

2. *Thunderbird parent renamed Thunderbird Technologies Corporation*
   MZLA Technologies becomes Thunderbird Technologies Corporation, covering the desktop and Android apps, Thundermail, Send and Appointment. No product changes announced.
   https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/

*Also worth a glance (unverified, single-author claims):* IEEE Spectrum guest piece alleges a "resolved" Claude jailbreak still worked days before Anthropic's IPO, no Anthropic comment included: https://spectrum.ieee.org/anthropic-ipo-security