ℹ️ Digest 2026-12-03

*Digest - 2026-12-03*

_TL;DR: Cloudflare pulls its post-quantum deadline from 2029 to 2027, Tailscale ships hybrid PQ handshakes by default, and a fully open 9B European model lands._

1. *Cloudflare moves full post-quantum deadline to 2027*
   Cloudflare is pulling its target for all RSA/ECC-dependent systems from 2029 to 2027, with PQ Merkle Tree Certificates in Q1 2027 and a requirement that critical vendors adopt PQC. It says 73% of human connections already use PQ encryption and cites a joint NSA/CISA/ONCD statement (not independently verified here).
   Why it matters: vendors in Cloudflare's chain now face a 2027 PQC deadline; check your own RSA/ECC exposure.
   https://blog.cloudflare.com/project-quantum-leap/

2. *Tailscale 1.106 enables hybrid ML-KEM-768 + WireGuard by default*
   When both peers run 1.106+, the handshake is hybrid post-quantum automatically; older peers fall back to plain WireGuard.
   Why it matters: upgrading all nodes closes the harvest-now-decrypt-later gap on tailnet traffic with no config.
   https://tailscale.com/blog/pqc-key-exchange

3. *OpenEuroLLM releases Prelude 9B under Apache 2.0*
   Dense 9B base model, ~10T tokens, 35 languages, with weights, training data, code and logs published. Not instruction-tuned yet; instruct version is in progress.
   Why it matters: a fully reproducible multilingual base model usable commercially.
   https://openeurollm.eu/blog/prelude-announcement

4. *S3 Wormhole relays traffic via S3 to avoid cross-AZ fees*
   Colin Percival's tool is free; the author estimates ~$5.92/hr at 10 Gbps vs ~$90/hr for direct cross-AZ transfer (author's estimate). Private preview, access by email request.
   https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html