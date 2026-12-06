*Digest - 2026-12-06*

_TL;DR: Intel won't fix a Hyper-Threading erratum in three recent CPU generations, Minisign 2 ships post-quantum signatures, and Project Gutenberg is still offline after a Nov 15 intrusion._

1. *Intel confirms "No Fix" Hyper-Threading erratum in Alder, Raptor, Meteor Lake*
   Intel's November spec updates list errata ADL095, RPL081, MTL085 and ARL080 (some Core Ultra 200U). One logical thread can delay instructions on its sibling thread under certain conditions. No silicon fix is planned and no CVE is assigned. Reported via TechPowerUp and others, not checked against Intel's document directly.
   Why it matters: any mitigation would come from motherboard/laptop BIOS updates, with no timeline. Watch OEM firmware if you run these parts on shared or latency-sensitive hosts.
   https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m

2. *Minisign 2 adds SLH-DSA post-quantum signatures*
   Hash-based SLH-DSA keeps public keys at 32 bytes, the same size as Ed25519, but is slower. Keys and signatures now carry a "minisign2" label, with `.minisig2` signature files.
   Why it matters: if you verify Minisign-signed releases, update your verifier. The post does not confirm that Minisign 1-only tools reject v2 signatures.
   https://00f.net/2026/12/04/minisign2/

3. *Project Gutenberg offline 3+ weeks after credential-based defacement*
   An intruder used the late CEO's credentials on Nov 15 to inject porn links into popular book pages. The project reports no data theft, deletion or encryption. Its host, UNC's security office, has not yet approved the site's return.
   Why it matters: a reminder to retire credentials of departed staff. Mirrors of the catalog may be needed meanwhile.
   https://www.theregister.com/security/2026/12/04/project-gutenberg-stuck-offline-after-vandal-turns-book-pages-into-smut-link-farm/5314326

*Quiet news day. Dropped: Tencent "65 unsolved math problems" claim (primary page was empty, so it couldn't be verified), OpenAI ad run-rate tweet (secondary).*