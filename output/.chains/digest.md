*Digest - 2026-12-22*

_TL;DR: OpenWrt patched an unauthenticated root RCE in uHTTPd, Anthropic shipped Opus/Sonnet 5.6 with new routing classifiers, and Moonshot launched a $0.30/M-token 1M-context Kimi K3.2 Flash._

1. *OpenWrt 25.12.7 fixes unauthenticated root RCE in uHTTPd*
   Anyone who can reach the router's web interface can run commands as root without authentication. The default firewall blocks WAN access to uHTTPd, so exposure is mainly LAN or other reachable networks. No CVE ID given in the announcement.
   Why it matters: upgrade now, and check whether the web UI is exposed beyond the LAN.
   https://lwn.net/Articles/1115634/

2. *Anthropic releases Opus 5.6 and Sonnet 5.6*
   Pricing is unchanged ($4/$20 and $2/$10 per M tokens). Thinking is always on, and requests that disable it return an error. Classifiers now reroute cryptography/number theory queries (both models) and LLM pretraining research (Opus only) to the 5.5 models. Sonnet 5.6 is slightly lower on Terminal-Bench 4.1 (67.9% vs 68.8%).
   Why it matters: API code that sets thinking off will break, and crypto or pretraining work may silently run on 5.5. Sonnet 5.6 costs about 10% more than 5.5 in Claude Code at default effort.
   https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6

3. *Moonshot launches Kimi K3.2 Flash*
   $0.30 input / $1.20 output per M tokens, cached input $0.006, 1M context, image and video input. Live in Kimi apps and Kimi Code. API and open weights are promised "in the coming weeks".
   Why it matters: a cheap long-context option to benchmark once the API opens. Page gives no numeric scores.
   https://www.kimi.ai/blog/kimi-k3-2-flash