*Digest - 2026-12-13*

_TL;DR: A Python JSON library flaw forced a Home Assistant emergency release, unpatched MediaTek router Wi-Fi bugs went public, and the STOP CSAM Act is heading for a House vote._

1. *Home Assistant 2026.12.2 fixes critical orjson flaws (RCE on serialization)*
   Trail of Bits disclosed orjson bugs on Dec 10 that can allow code execution when serializing untrusted data. HA swapped in a fork (meteorjson); Nabu Casa disabled remote access via Link on 2026.12.1 and older. No known exploitation.
   Why it matters: if you run HA, Music Assistant or ESPHome, update today; remote access stays off until you do.
   https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/

2. *MediaTek mt_wifi AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS*
   Uncoordinated disclosure on oss-security covers the proprietary driver in stock firmware from GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and others. Tested on GL-MT6000 (mt_wifi 7.6.7.1); the author found no fix in the examined firmware for the auth bypasses, the brute-forceable WPA3 RNG or the DoS.
   Why it matters: no vendor patch yet; the author suggests OpenWrt with the open mt76 driver.
   https://www.openwall.com/lists/oss-security/2026/12/12/5

3. *Green: STOP CSAM Act reportedly attached to the FY2027 NDAA*
   Per Matthew Green, the bill strips provider liability protections, pushing Apple and Google to scan encrypted cloud content, with minimal E2EE exceptions. It is reportedly held up in the House alongside FISA 702 renewal.
   Why it matters: the House is the pressure point; the post urges contacting representatives. This is an advocacy source, so check the bill text.
   https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/

*Also worth a glance:* OpenAI posted math preprints (abc conjecture, odd zeta independence) and an Extended Riemann Hypothesis proof claimed to pass Lean checks; all unverified by independent mathematicians · [Acorn co-founder Chris Curry dies at 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)