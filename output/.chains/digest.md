*Digest - 2027-01-02*

_TL;DR: A Vim modeline bug gives command execution from a crafted text file, France's ID agency was breached a second time this year, and Anthropic has apologized for sharing Claude chat and location data._

1. *Vim < 9.2.1608: opening a crafted file can run OS commands (CVE-2026-160591)*
   A modeline can set terminal key codes, which turn the terminal's own replies (such as the cursor position report) into keypresses that run commands. It needs terminal Vim on a Unix-like system with `modeline` enabled. CVSS v4 is 8.5, and the advisory was published Dec 27.
   Why it matters: `set nomodeline` does not cover every path, according to the advisory as quoted in HN comments, so update to 9.2.1608 or later.
   https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh

2. *France Titres (ANTS) breached again, Dec 31*
   The agency for ID cards, passports and driving licences took its online services down. A hacker calling themselves OxRuby claims 5.4M civil records, about 5M driver's licence applications and 70K ID and passport copies. Le Monde saw a sample with real ID photos. The interior minister first said nothing was exfiltrated, then the ministry said personal data appeared compromised.
   Why it matters: the breach lands while France pushes ID-based age checks for social media.
   https://reclaimthenet.org/france-ants-id-agency-hacked-again-social-media-id-checks

3. *Anthropic apologizes for sharing Claude chat and location data*
   Bloomberg reports the apology. I could not read the article, so what was shared and with whom is unconfirmed. HN commenters (unverified) mention a class action in N.D. Cal. and a Dutch regulator complaint.
   https://news.ycombinator.com/item?id=51160796

*Also worth a glance:* Grok terms of use claim an irrevocable right to reproduce and redistribute user work (437 pts, not read) https://news.ycombinator.com/item?id=51152617 · Microsoft TRELLIS.3 (870 pts) https://microsoft.github.io