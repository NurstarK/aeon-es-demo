*Digest - 2026-12-09*

_TL;DR: HashiCorp widened its incident to HCP Terraform and suspended the service, a Google-authored paper shortens quantum ECC key recovery to about 21 seconds, and Google shipped Nano Banana 3._

1. *HashiCorp: unauthorized access in HCP Terraform, service suspended (HCSEC-2026-64 update)*
   The Dec 9 update adds a new finding beyond the CI compromise reported yesterday: access inside the HCP Terraform environment. HashiCorp suspended HCP Terraform services while it investigates. Self-managed products (Vault, Terraform, Packer, Consul, Nomad) are out of scope, and official releases and HashiCorp-maintained providers are verified authentic. No client data impact confirmed yet.
   Why it matters: HCP Terraform users have runs blocked now and should review activity logs, pin provider versions with lock files, and hold off on automated upgrades.
   https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844

2. *Paper: quantum ECC attack fits inside most cryptocurrency block times*
   Khattar, Zalcman, Ekerå, Babbush and Gidney (arXiv 2612.13694, submitted Dec 8) show that distributing Shor's post-key phase across primed machines (at most 13 quantum-networked or 37 classically networked) recovers a secp256k1 private key in about 21 seconds on a fast-clock superconducting architecture. They put Bitcoin on-spend attack success at about 96%, up from about 61%, and call it a concern for Ethereum for the first time.
   Why it matters: it strengthens the case for post-quantum migration of spend paths. It is a theoretical resource estimate, not a demonstrated attack.
   https://arxiv.org/abs/2612.13694

3. *Google launches Nano Banana 3 image model*
   Rolling out from Dec 8: tap or prompt-based object isolation, layer splitting into background/objects/text, hex-code recoloring, transparent backgrounds, and editable SVG output via the API and Flow. Native 1K/2K with upscaling to 4K/8K. Available in the Gemini API (paid tier), AI Studio and Antigravity. Pricing was not stated. Outputs carry SynthID and C2PA.
   Why it matters: editable layered and SVG output makes it usable in design pipelines, not just for one-shot generation.
   https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/

*Also worth a glance:* Soghoian on keeping NSA out of choosing new internet encryption standards (https://soghoian.net/blog/internet-needs-new-locks/) · Google's Anneal, formal verification of Rust in Lean 4 (https://github.com/google/anneal)