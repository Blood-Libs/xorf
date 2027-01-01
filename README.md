# xorf

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/xorf/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/xorf/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/xorf@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/xorf/](https://blood-libs.github.io/xorf/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 2.827 ms | 3.447 ms | **Blood 1.22× faster** |
| WASM32 `Oz` gz | 8.7 KiB | 15.0 KiB | -42% |
| Native ELF / RSS | 168.7 KiB / 4680 KiB | 327.0 KiB / 6420 KiB | -48% ELF |
| LLVM Tests | 19/19 passed (1.05s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) port of [`xorf 0.13.0`](https://github.com/ayazhafiz/xorf): fast, compact static approximate membership filters (**`Xor8`**, **`Xor16`**, **`BinaryFuse8`**, and **`BinaryFuse16`**) with **bit-exact parity** to upstream `xorf 0.13.0`, zero capabilities (`caps: []`), zero `unsafe`, zero external dependencies, and freestanding `wasm32-unknown-unknown` compatibility.

## Highlights

- **Bit-exact upstream parity:** Matches `xorf 0.13.0` (`default-features = false, features = ["binary-fuse"]`) across SplitMix64 seed progression, MurmurHash3 `fmix64` (`murmur64` / `mixsplit`), Lemire fast-range reduction (`reduce` and `reduce64` via `std.u64.mul_hi`), peeling hypergraph construction, the `FastFilter/xorfilter#50` segment-length boundary fallback (`n = 11,515`), fingerprint layout, and 3-probe XOR membership lookup.
- **Zero-allocation hot paths (`@budget(max_heap_allocs: 0)` proven):** `contains_digest`, `contains_bytes`, `contains_many`, `count_digests`, `to_bytes_into`, and `dma_copy_descriptor_to` perform **0 heap allocations** across all four filter types.
- **Portable validated binary codec:** Deterministic little-endian `to_bytes`, `to_bytes_into`, and `from_bytes` with strict header, length, and descriptor invariant checks (power-of-two `segment_length`, exact mask, exact fingerprint count) so deserialized filters never trap on lookup.
- **20-byte DMA descriptor compatibility:** `Descriptor.to_dma_bytes_into` and `Descriptor.from_dma_bytes` match `xorf 0.13.0`'s `DmaSerializable` layout byte-for-byte.
- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `std`-only.

## Filter Comparison

| Filter | Fingerprint Width | Typical Size (large sets) | Empirical FPR | False Negatives |
|---|---|---|---|---|
| `BinaryFuse8` | 8 bits | ~9.04 bits/key | < 0.4% (~2⁻⁸) | 0% |
| `BinaryFuse16` | 16 bits | ~18.08 bits/key | < 0.002% (~2⁻¹⁶) | 0% |
| `Xor8` | 8 bits | ~9.84 bits/key | < 0.4% (~2⁻⁸) | 0% |
| `Xor16` | 16 bits | ~19.68 bits/key | < 0.002% (~2⁻¹⁶) | 0% |

## Usage

### Constructing & Querying Filters

```blood
let keys: [u64; 4] = [101u64, 202u64, 303u64, 404u64]

// BinaryFuse8 (recommended for space efficiency)
let bf: xorf.BinaryFuse8 = xorf.BinaryFuse8.try_from_digests(keys)?
assert bf.contains_digest(202u64)

// Xor16 (ultra-low <0.002% false positive rate)
let xf: xorf.Xor16 = xorf.Xor16.from_digests(keys)?
assert xf.contains_digest(404u64)

// Deterministic custom seed
let seeded: xorf.BinaryFuse8 = xorf.BinaryFuse8.try_from_digests_with_seed(keys, 42u64)?
assert xorf.contains_all(seeded, keys)
```

### Handling Potential Duplicate Keys

All filter constructors assume distinct keys (matching upstream `xorf`). Use `*_dedup` when the input slice may contain duplicates:

```blood
let raw: [u64; 5] = [7u64, 42u64, 7u64, 99u64, 42u64]
let filter: xorf.BinaryFuse8 = xorf.BinaryFuse8.try_from_digests_dedup(raw)?
assert filter.contains_digest(7u64)
assert filter.contains_digest(42u64)
assert filter.contains_digest(99u64)
```

### Byte-Slice Digesting & Zero-Allocation Batch Probes

```blood
let hello: [u8; 5] = [104u8, 101u8, 108u8, 108u8, 111u8]
let digests: [u64; 1] = [xorf.hash_bytes(hello)]
let filter: xorf.Xor8 = xorf.Xor8.from_digests(digests)?
assert filter.contains_bytes(hello)

let out: [bool; 1] = [false]
let hits: u64 = filter.contains_many(digests, mut out)
assert hits == 1u64 && out[0u64]
```

### Portable Serialization & Deserialization

```blood
let keys: [u64; 3] = [1u64, 2u64, 3u64]
let filter: xorf.BinaryFuse16 = xorf.BinaryFuse16.try_from_digests(keys)?

// Allocating convenience helper
let wire: Vec<u8> = filter.to_bytes()
let restored: xorf.BinaryFuse16 = xorf.BinaryFuse16.from_bytes(wire.view_of())?
assert restored.descriptor() == filter.descriptor()
assert xorf.contains_all(restored, keys)

// Zero-allocation serialization into a preallocated buffer
let buf: Vec<u8> = Vec.filled<u8>(filter.serialized_len(), 0u8)
let written: u64 = filter.to_bytes_into(mut buf.slice_mut(0u64, filter.serialized_len()))?
assert written == filter.serialized_len()
```

## Parity Coverage vs Upstream `xorf 0.13.0`

| Feature / Component | Upstream `xorf 0.13.0` | Blood `xorf` (`v0.1.0`) | Notes |
|---|---|---|---|
| `BinaryFuse8` / `BinaryFuse16` | Yes | **Bit-exact** | Exact peeling, boundary fallback (`#50`), `Descriptor` |
| `Xor8` / `Xor16` | Yes | **Bit-exact** | Exact block sizing, 3-queue peeling, fingerprints |
| `splitmix64`, `murmur64`, `mixsplit`, `rotl64`, `reduce`, `reduce64`, `fingerprint` | Yes | **Bit-exact** | `reduce64` uses `std.u64.mul_hi` |
| `Filter` trait & batch helpers | `Filter<u64>` | `Filter`, `contains_all`, `count_present`, `contains_many` | Zero-alloc hot paths |
| DMA descriptor (`20` bytes LE) | `DmaSerializable` | `Descriptor.to_dma_bytes_into` / `from_dma_bytes` | Bit-exact 20-byte layout |
| Portable binary codec | `serde` / `bincode` | Built-in validated `"XORF"` v1 LE codec | Zero external deps; zero-alloc `to_bytes_into` |
| Deterministic byte-slice helper | `HashProxy` (arbitrary `Hasher`) | `hash_bytes` / `hash_bytes_with_keys` (SipHash-2-4) + `contains_bytes` | Zero-alloc, deterministic |
| `BinaryFuse32` / `Xor32` | Yes | Planned | 8-bit & 16-bit cover primary memory/FPR tradeoffs |
| Legacy `Fuse8` / `Fuse16` / `Fuse32` | Deprecated upstream | Omitted | Replaced by `BinaryFuse*` upstream |
| `uniform-random` unused-slot fill | Optional (`rand`) | Omitted (`caps: []` determinism) | Zero-initialized unused slots match `default-features = false` |

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `xorf` 0.13.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4232930378483411550`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Workload — `339-xorf` (Blood `xorf` vs Rust `xorf = "=0.13.0"`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 2.827 ms/call | 3.447 ms/call | **Blood 1.22× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 4680 KiB | 6420 KiB | -27% |
| **Native ELF binary** (stripped release) | 168.7 KiB | 327.0 KiB | -48% |
| **Release build time** (cold) | 5.0s | 7.6s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 5.154 ms/call | 4.008 ms/call | Rust 1.29× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 30.6 KiB / **11.1 KiB** | 47.1 KiB / 14.5 KiB | -23% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 18.9 KiB / **8.7 KiB** | 34.7 KiB / 15.0 KiB | -42% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0 refused=0` (1.05s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.22× faster natively** (`2.827 ms` vs `3.447 ms`) and Rust leads **1.29×** in WASM32 (-42% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -27% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream `ayazhafiz/xorf` (`0.13.0`) and algorithmic attribution.
