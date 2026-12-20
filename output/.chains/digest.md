Only two items cleared the filter today, so I classified it `DIGEST_THIN` and sent no notification.

**Survivors**
1. **1Password root-cause analysis.** A fake LinkedIn recruiter's coding exercise compromised a developer's personal machine on Nov 14. The attacker then moved to the corporate Linux machine and stole a GitHub token. Private repos were downloaded from Nov 17. Malicious code ran in production for 24 minutes on Nov 19 before rollback. Only the US environment was affected, and 1Password says no vault data was accessed. It is retiring corporate Linux devices and moving recovery codes from six digits to ten alphanumeric characters. Source: [The Register](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662).
2. **TypeScript 7.1 Content Mappers.** This is a plugin system in `tsc` that lets `.sql`, `.toml`, `.vue` and `.graphql` files be imported into `.ts` with full type checking and no generated `.d.ts` files. You still need a bundler or loader to run the code. Source: [colinhacks.com](https://colinhacks.com/essays/typescript-content-mappers).

**Dropped**
- Cloudflare fingerprinting: the only source was an image.
- Anthropic and Opus 5.5 threads: opinion, not verifiable facts.
- Birch and Swinnerton-Dyer rank conjecture preprint: unverified.
- Google sign-in for search: no verifiable detail fetched.

The xAI X search was skipped because `XAI_API_KEY` wasn't in this run's keys (`key-unset`). The WebSearch query returned only stale, undated results.

## Summary
- Read the skill, memory and recent logs, then gathered from the HN front page, one WebSearch and two WebFetch reads of primary sources.
- Created `memory/logs/2026-12-20.md` with the digest entry.
- Added a row to the "Recent Digests" table in `memory/MEMORY.md`.
- Follow-up: set `XAI_API_KEY` for this skill if you want X coverage. Thin days have been recurring (12-16, 12-19, 12-20).
