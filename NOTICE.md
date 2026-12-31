# Attribution & Third-Party Notices

This repository (`xorf`) is an independent, pure-Blood (`v0.0.26`) implementation
and API port of the Rust `xorf` crate for static approximate membership filters.

## Upstream Reference Studied

- **Project:** [`ayazhafiz/xorf`](https://github.com/ayazhafiz/xorf)
- **Version:** `0.13.0` (crates.io VCS commit `99bdd9669d0e9183bede4fa1d4bf651ad52c75cb`)
- **Upstream License:** MIT License
- **Upstream Copyright Notice (preserved from upstream `LICENSE`):**
  - Copyright (c) 2019 hafiz

## Algorithmic & Primitive References

- **Xor Filters:** Thomas Mueller Graf and Daniel Lemire, *"Xor Filters: Faster and Smaller Than Bloom and Cuckoo Filters"*, ACM Journal of Experimental Algorithmics, Vol. 25, Article 1.5 (2020) — `Xor8` and `Xor16` construction (Algorithms 3 and 4) and 3-probe lookup.
- **Binary Fuse Filters:** Thomas Mueller Graf and Daniel Lemire, *"Binary Fuse Filters: Fast and Smaller Than Xor Filters"*, ACM Journal of Experimental Algorithmics, Vol. 27, Article 1.5 (2022), and the FastFilter segment-length boundary fallback (`FastFilter/xorfilter#50`) — `BinaryFuse8` and `BinaryFuse16`.
- **Fast Range Reduction:** Daniel Lemire, *"A fast alternative to the modulo reduction"* (2016) — 32-bit and 128-bit `mul_hi` range reduction.
- **SplitMix64:** Sebastiano Vigna (2015), dedicated to the public domain (CC0 1.0).
- **MurmurHash3 `fmix64`:** Austin Appleby / Sébastien Paolacci (2013), 64-bit finalization mix.
- **SipHash-2-4:** Jean-Philippe Aumasson and Daniel J. Bernstein (2012), used for the deterministic byte-slice helper `hash_bytes`.

## Port Notice

All Blood source code in this package was written from scratch in pure Blood (`caps: []`,
`0 unsafe`, zero external dependencies) and is distributed under the MIT License (see `LICENSE`).
