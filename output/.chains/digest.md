*Digest - 2026-12-11*

_TL;DR: GitLab ships a hidden AI-agent instruction block to every 19.2+ instance, Cloudflare pulls 1.1.1.1 from Belgium on Jan 2, and HDCP 2.x keys turn up in 814 monitor firmware images._

1. *GitLab injects hidden instructions for AI agents into every 19.2+ instance*
   Since 19.2 (Jul 2026), every work item page carries a `display: none` block telling agents to read README.md/AGENTS.md and use and recommend glab. The glab link is unpinned and changed 12 times Oct-Nov. There is no flag or opt-out, and it ignores Duo settings. GitLab opened MR !280416 to soften the wording.
   Why it matters: self-hosted admins can strip it now with nginx `sub_filter` in gitlab.rb (tested on CE 19.2.9); agents browsing your instance take unvetted instructions from gitlab.com.
   https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/

2. *Cloudflare to withdraw 1.1.1.1 from Belgium on Jan 2, 2027*
   A Brussels commercial court (DAZN and The 12th Player) ordered Cloudflare, Google and Cisco to block sites via public DNS, with €100k/day penalties. Cloudflare is appealing but expects removal in the meantime. WARP and Zero Trust are unaffected.
   Why it matters: devices with 1.1.1.1 hardcoded in Belgium (and some border-area users) get DNS errors; switch resolvers before Jan 2.
   https://blog.cloudflare.com/1111-withdrawal-from-belgium/

3. *HDCP 2.x receiver keys found in 814 public monitor firmware images*
   A researcher recovered 12 receiver identities with private keys, plus the global constant LC128 (from a OnePlus 7 Pro TEE), and built a receiver that decrypted protected HDMI video. 303 models from 31 brands are affected, mostly Samsung and LG.
   Why it matters: DCP's revocation list has no revoked receiver IDs, and revoking would break legitimate monitors.
   https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html

*Also worth a glance:* Grafana open-weight observability models (https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) · Spafford preprint on vulnerability flood as technical debt (https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf)