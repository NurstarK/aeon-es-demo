*Digest - 2026-12-14*

_TL;DR: A French Treasury intrusion via a fresh Microsoft bug, a Predator spyware supply-chain exposé, and a no-permission MacBook keystroke side channel._

1. *French Treasury directorate breached via recently disclosed Microsoft flaw*
   Attacker got into the Direction générale du Trésor system overnight Dec 9-10 by exploiting a recently disclosed critical vulnerability in a Microsoft application. Services were taken offline; the notice does not say what data was accessed.
   Why it matters: fast exploitation of a new Microsoft bug against government targets, so patch-lag on internet-facing Microsoft apps is the exposure to check this week.
   https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/

2. *Lighthouse Reports: US firm Kryptos Logic supplied exploits behind Predator spyware*
   Per Amnesty's Security Lab, exploit files (Smack, Crank, Molly, Yaba) from Kryptos Logic were needed for Intellexa's Predator, and records show use after the first US sanctions. Kryptos Logic disputes parts of the findings and denies a link to downstream use.
   Why it matters: puts exploit-broker supply chains, not just spyware vendors, in the sanctions and policy frame.
   https://www.lighthousereports.com/investigation/hidden-exploits/

3. *keytremor: MacBook motion sensors can recover typed text, no permissions needed*
   Open-source research reads the accelerometer/gyroscope at ~800 Hz from any ordinary app; 87.9% character recovery after a language-model step, on one MacBook Air M5 and one typist, with training on the victim's own typing. Includes `keytremor whoreads` to list processes using the sensor.
   Why it matters: a practical detection step exists now, but cross-user generalization is unmeasured, so treat as a risk signal, not a proven attack.
   https://github.com/ds-kimi/keytremor

*Also worth a glance:* HCP Terraform still down after the weekend (follow-up to the Dec 8-9 HashiCorp items), https://status.hashicorp.com · Google Antigravity CLI issue: 287 GB written in ~3.5h for a 25 MB log, https://github.com/google-antigravity/antigravity-cli/issues/1641