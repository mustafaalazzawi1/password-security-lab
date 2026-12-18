# Provenance and claim boundaries

**Report owner:** Mustafa Al Azzawi. **Prepared:** 25 November 2026.

Mustafa Al Azzawi directed this independent study. Codex prepared the scripts, ran the synthetic experiments on Linux and drafted the analysis and report. All reported measurements come from the 25 November 2026 runs. An earlier presentation provided background only. The measurements are independent of any earlier coursework.

The experiment starts with a readable copy of synthetic hashes and measures candidate verification. It makes no claims about USB payloads, device compromise, remote access or data extraction.

## Tool provenance

- John the Ripper **core 1.9.0**, built from the official Openwall source with `make -j2 linux-x86-64`.
- Archive: `https://download.openwall.net/pub/projects/john/1.9.0/john-1.9.0.tar.xz`.
- Observed SHA-256: `0b266adcfef8c11eed690187e71494baea539efbd632fe221181063ba09508df`.
- This digest pins the fetched archive for reproducibility; it is not a claim of independent GPG signature verification.
- John uses the host's generic `crypt(3)` implementation for these `$6$` fixtures. OpenSSL creates the hashes; its exact version is in the evidence.
- No GPU, distributed cracking, rules engine, stolen dataset, or performance tuning was used.

## Public copy contents

The package contains synthetic accounts, demonstration data, source code, recorded evidence, analysis and references. The earlier slides remain outside the package.
