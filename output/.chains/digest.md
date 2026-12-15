*Digest - 2026-12-15*

_TL;DR: An unpatched iOS sandbox escape went public after five months of Apple silence, Chrome's P-256 CA-key cutoff has a certificate-renewal checklist, and OpenAI shipped a voice-driven computer-use agent._

1. *Researcher publishes iOS sandbox-escape "hotd0g" after Apple stalls on report*
   Public repo claims a sandbox escape on iOS 15.0 through 27.3 RC via the siriactionsd XPC service (bookmark resolution without an access check) plus a PhotosFileProvider path traversal. The author says it reads and writes other apps' containers and media but not Keychain, TCC or live Health data. Reported 2026-07-24, no fix shipped. Claims are the author's, unverified, and no full exploit is included.
   Why it matters: no patch exists, so expect copycat exploit chains; treat sensitive devices as exposed to anything that already has code execution.
   https://github.com/lostfnm/hotd0g

2. *Let's Encrypt: moving server keys to P-384 ahead of Chrome's March 15, 2027 P-256 CA cutoff*
   Chrome (announced Dec 3) stops trusting P-256 CA keys from 2027-03-15. Let's Encrypt's own chain is already P-384, so it is unaffected, but the P-256 server key your ACME client generates is the remaining exposure. Certbot 5.11+, acme.sh 3.1.8+ and lego 5.9+ default to P-384. Caddy, Traefik, cert-manager and others need a setting change, and clients with key reuse (`reuse_key`, `rotationPolicy: Never`) keep the old key until that is changed too.
   Why it matters: change the client setting, force one renewal, then check every endpoint, including CDNs and load balancers that may serve a different cert.
   https://sslboard.com/blog/p384-certificates-lets-encrypt.md/

3. *OpenAI ships Skydive, voice/text computer control on GPT-6*
   Sees the screen, clicks, types and navigates apps while you watch. OpenAI claims it is over 10x faster than ChatGPT's existing computer use. It is rolling out in the macOS ChatGPT app to Pro users outside the EEA, Switzerland and the UK, and to Business Premium users globally. Windows is "coming soon".
   Why it matters: an agent with full screen control is a new prompt-injection surface for anyone enabling it on a work machine.
   https://openai.com/index/meet-skydive/

*Also worth a glance:* Spanish court orders Proton to block sites at LaLiga's request, per Proton's own post (https://twitter.com/ProtonVPN/status/2132843995231666445) · HCP Terraform outage still on HashiCorp's status page (https://status.hashicorp.com), follow-up to Dec 8-9