*Digest - 2026-12-24*

_TL;DR: A Dutch court banned Meta camera-glasses sales on GDPR grounds, Nvidia said it will build frontier language models, and Rust 1.101.0 shipped._

1. *Amsterdam court bans Meta camera-glasses sales in the Netherlands*
   In preliminary injunction proceedings, the court found the glasses violate the GDPR because bystanders' data goes to Meta's servers without consent. It ordered an immediate sales ban and barred further processing of stored recordings, including AI training. Penalties are EUR 100,000 per day (sales ban capped at EUR 10M). The ruling is provisionally enforceable even if Meta appeals.
   Why it matters: this is the first court-ordered halt on camera wearables under the GDPR. Other EU regulators and plaintiffs now have a template, and the training-data bar affects Meta's AI pipeline.
   https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct

2. *Rust 1.101.0 released*
   Adds configurable default build profiles (`build.profile`, `install.profile`), stable `#[optimize(size|speed|none)]`, stable `trim-paths`, and `SyncView`. Cargo now fetches git dependencies through the `git` CLI by default; `net.git-fetch-with-cli=false` restores the old behavior.
   Why it matters: the git CLI default can change SSH and credential behavior in CI. Check builds that use git dependencies.
   https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/

3. *Huang: Nvidia will be a frontier AI model company*
   In a No Priors interview released Dec 22, Huang said Nvidia is pushing Nemotron-4 toward the language-model frontier, with partners such as Mistral, Perplexity and Cognition fine-tuning the base models. The claims are single-source (Huang's own interview).
   https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda

*Also worth a glance:* Samsung moves SmartThings API access for Home Assistant behind a paywall (https://community.smartthings.com/t/changes-to-the-smartthings-integration-for-home-assistant-what-s-happening-and-what-you-need-to-do/311942)