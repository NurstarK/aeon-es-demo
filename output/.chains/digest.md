*Digest - 2026-12-30*

_TL;DR: A 26-year-old glibc bug gives local root on most mainstream Linux distros; the fix has been out since Dec 8. Quiet day otherwise._

1. *glibc local root via OUTPUT_CHARSET (CVE-2026-136270)*
   Researchers show an unprivileged user can get a root shell through `su` and other setuid binaries. The UTF-7 converter fails to null-terminate output, which leads to a format-string flaw. Debian 11-13, Ubuntu 20.04-26.04 desktop, RHEL 8/9, Fedora 45, Amazon Linux 2023, Arch and openSUSE 15.6 were tested as exploitable. It needs at least one language's translations installed. Alpine/musl, most containers and server images without language packs are not affected. No exploit code is published.
   Why it matters: upstream fixed it on Dec 8 (commit 360590d3), so the action today is to update glibc on multi-user Linux hosts and workstations.
   https://wakefield.co/research/glibc-local-privilege-escalation

*Also worth a glance (unverified, primary not fetched):* Spain arrests a man suspected of an AI-powered cyberattack on its traffic authority (Reuters, fetch blocked) https://www.reuters.com/technology/spain-arrests-man-suspected-ai-powered-cyberattack-traffic-authority-2026-12-30/ · California to give customers a right to speak to a human (WaPo, fetch blocked) https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/

_Thin news day: one verified item cleared the bar. The Google Gemini exfiltration story, still at the top of HN, was covered yesterday._