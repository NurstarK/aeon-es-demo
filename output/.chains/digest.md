*General - 2026-12-27*

_TL;DR: Google adds crypto-breaking guardrails to Gemini, Epoch puts the open-model lag behind the frontier at about 11 months, and Asahi Linux makes progress on M3 and M5 Macs._

1. *Google DeepMind adds cryptanalysis safeguards to Gemini*
   Google will update its prohibited-use policy to ban using its models to weaken widely used cryptography. Safeguards are rolling out on its latest models (Carbon, Neon). Defensive work such as PQC porting and proof checking stays allowed, and Google admits the guardrails may refuse some legitimate requests.
   Why it matters: if you do legitimate crypto research or PQC migration with Gemini, expect false-positive refusals.
   https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/

2. *Epoch: laptop-sized open models trail the frontier by about 11 months*
   Open-weight models under 40B parameters reach frontier capability about 11.2 months later (90% CI 9.8-12.2). The lag has widened from 6.3 months in Jan 2024 to 16.2 months now. Meta's Muse Glimmer 1.5 (30B) leads at 156.3 ECI. Epoch forecasts a laptop-sized match for Claude Fable 5 around mid-2027.
   Why it matters: this is a planning baseline for local-inference and on-device agent roadmaps.
   https://epoch.ai/data-insights/laptop-open-models-eci-gap

3. *Asahi Linux 7.4 progress report: M5 boots, M3 virtualization*
   Initial M5 DeviceTrees are enough to boot to a framebuffer. M3 gets CPU operating-point data and the virtualization workarounds, so hardware-accelerated VMs should work on M3. A TAS2770 clock-edge fix landed in Linux 7.4 and resolves speakersafetyd crashes at 96 kHz.
   Why it matters: M3 owners are closer to a usable Asahi setup.
   https://asahilinux.org/2026/12/progress-report-7-4/

*Also worth a glance:* New SHA-512 collision paper is on HN (335 pts, [eprint 2026/3595](https://eprint.iacr.org/2026/3595)). I couldn't fetch it (403), so the claims are unverified. Prior work covers only reduced-round variants (about 38 of 80 steps), not full SHA-512. · [Dav1d 1.6.0](https://jbkempf.com/blog/2026/dav1d-1.6.0/) released.