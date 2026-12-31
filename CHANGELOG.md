# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, zero external dependencies) port of `xorf 0.13.0`.
- Bit-exact hash & bit primitives (`hash.blood`): `splitmix64`, `murmur64`/`mix64`, `mixsplit`/`mix`, `rotl64`, `reduce`, `reduce64` (`std.u64.mul_hi`), `fingerprint`, deterministic zero-alloc SipHash-2-4 (`hash_bytes` / `hash_bytes_with_keys`), `dedup_digests`, `XorfError`, and the `Filter` trait with generic `contains_all`, `count_present`, and `contains_bytes_with`.
- `Xor8` (`xor8.blood`) and `Xor16` (`xor16.blood`) static membership filters with `from_digests`, `try_from_digests_with_seed`, `try_from_digests_with_limit`, `from_digests_dedup`, `from_parts`, `contains_digest`, `contains_bytes`, `contains_many`, `count_digests`, and metadata accessors.
- `BinaryFuse8` (`bfuse8.blood`) and `BinaryFuse16` (`bfuse16.blood`) static membership filters with `Descriptor`, `calculate_segment_length`, `calculate_size_factor`, `hash_of_hash`, exact `FastFilter/xorfilter#50` segment-length boundary fallback, and 20-byte DMA descriptor serialization (`to_dma_bytes_into` / `from_dma_bytes`).
- Validated portable binary codec (`codec.blood`) with `serialized_len`, zero-alloc `to_bytes_into`, `to_bytes`, and strictly validated `from_bytes` for all four filter types.
- Comprehensive test suite (19 tests including bit-exact `xorf 0.13.0` fingerprint KATs, upstream `n = 11,515` boundary construction regression, 50,000-key verification, empirical FPR bounds, `@budget(max_heap_allocs: 0)` hot-path proofs, and `std.Tape` property/fuzz tests).
