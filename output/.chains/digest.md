*Digest - 2026-12-01*

_TL;DR: Anthropic's lattice-cryptography results drew same-day assessments from CIRG and Cloudflare saying NIST PQC standards are not broken, and a Linux kernel USB root exploit write-up went public._

1. *Anthropic lattice-crypto paper: CIRG and Cloudflare say ML-KEM/ML-DSA are not compromised*
   Anthropic published a quasi-polynomial quantum algorithm against some module-lattice problems (Ring/Module-LWE). CIRG (Nov 30) calls the cost "galactic" for the NIST parameters (n fixed at 256, rank k raised). Cloudflare says it needs billions of logical qubits and is purely theoretical.
   Why it matters: no change to the PQC migration, but CIRG advises hybrids, the highest security level each application supports, and crypto-agile designs.
   https://cirg.org/statements/1/
   https://blog.cloudflare.com/pq-is-still-safe/

2. *usb2shell: CVE-2026-98232 gives root from a USB plug-in on Linux 6.5+*
   A stack out-of-bounds bug in SCSI `scsi_cdl_enable()` fires during the automatic device scan with no mount or login. The PoC got root on stock Debian 6.12 with KASLR. Fixed in 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3. The fix has been upstream since Sep 9; the full write-up is dated Nov 30.
   Why it matters: any host with physical USB exposure is affected until patched. Check vendor backports, or use USBGuard / `authorized_default=0` and disable `usb-storage`/`uas` where unneeded.
   https://usb2shell.com/

*Also worth a glance:* Nvdriver, a clean-room Rust Linux driver for Nvidia GPUs, is at 800+ points on HN (https://github.com/QuixiAI/nvdriver, not independently verified) · Dario Amodei, "We Must Pace the Frontier, Part 2" (https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

_Thin day: only two items cleared the verification bar._