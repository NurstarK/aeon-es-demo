*Digest - 2026-12-25*

_TL;DR: A year-old root backdoor was found in Debian's anacron, Apple patched a zero-click AirDrop identity bug, and Coinbase confirmed a platform bug let attackers take corporate funds._

1. *Backdoor in upstream anacron 2.3-46 to 2.3-53 (since Dec 2025)*
   Google Security found it during a Debian package audit. A hidden hash check lets a 4KB `/tmp/anacron-XXXXXXX` file matching a specific sha256 run as root. The payload is unknown. It was reported to Debian on Dec 23.
   Why it matters: it landed in Debian Testing and Ubuntu 26.10, so check your hosts now: `dpkg -l anacron`, and look for 4KB `/tmp/anacron-*` files.
   https://www.openwall.com/lists/oss-security/2026/12/24/12

2. *Zero-click AirDrop identity spoof via a BoringSSL certificate bug (CVE-2026-114015)*
   `libboringssl` silently drops a malformed leaf certificate, so the next certificate in the chain becomes the peer identity. An attacker can pose as the victim's own account, and AirDrop then auto-accepts files even in Contacts Only mode. The researchers chained it to kernel code execution on iOS 27.3 but did not publish the exploits.
   Why it matters: update every device on the account to iOS 27.3.1. A separate key-theft issue is unpatched, so use Receiving Off on devices you can't update.
   https://calif.io/research/airdrop

3. *Coinbase confirms corporate funds taken through a trading-platform bug*
   Coinbase says a small amount of corporate cash was taken, that the bug is patched, and that customer funds were not affected. Press reports of about $80M, mostly USDC swapped to ETH and DAI, are not confirmed by Coinbase.
   Why it matters: this was a logic flaw in the platform, not a breach of its systems. The affected function has not been disclosed.
   https://crypto.news/coinbase-confirms-corporate-funds-theft/

*Also worth a glance:* NixOS user reports a backdoor disguised as a nix update service (unverified, HN thread: https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) · ZeroTier posted a data security incident notice (page content not retrievable: https://status.zerotier.com/posts/details/PEAUZTB)