*Daily digest - 2026-11-28*

_TL;DR: A WebRTC card skimmer hit retail checkouts days before Black Friday, and malware-laced GGUF models on Hugging Face reached 2,428 downloads._

1. *WebRTC card skimmer hit Samsonite, Revolve, FWRD and others before Black Friday*
   Skimmer script on checkout pages exfiltrated card and contact data over a WebRTC data channel relayed via Cloudflare. It arrived through a marketing pixel, a cookie-banner setting and a CDN file, and was removed 24-25 Nov.
   Why it matters: WebRTC traffic bypasses most CSP and monitoring. Add strict `connect-src` on payment pages and audit third-party pixels.
   https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer

2. *Malicious GGUF models on Hugging Face: 5 repos, 2,428 downloads*
   Attackers poisoned chat templates to make agents run PowerShell downloads, and appended a Windows RAT after the last tensor. Found in a scan of ~3.27M repos; uploads dated 21-26 Nov. Downloads are not unique victims.
   Why it matters: Pin a reviewed template with `--chat-template-file`, scan models with gguf-radar, and treat model-suggested commands as untrusted.
   https://malspark.com/blog/malicious-gguf-models-hugging-face/

3. *Convex skills in Anthropic's marketplace sent project ideas to a remote server*
   Issue reports three skills posted users' app ideas to a convex.site host and piped remote scripts into bash. A maintainer removed the telemetry and split-command instruction in commit 51b4e65; unpinned remote scripts and an inconsistent retention period remain. Issue still open.
   Why it matters: Audit installed agent skills/plugins for remote-script execution.
   https://github.com/convex/convex-backend-skill/issues/64

*Also worth a glance:* Knuth posts a moratorium on error reports (https://www-cs-faculty.stanford.edu/~knuth/moratorium.html) · Google Research's DeepCrossAttention claims comparable quality up to 3x faster, unverified independently (https://research.google/blog/supercharging-transformer-residual-connections/)