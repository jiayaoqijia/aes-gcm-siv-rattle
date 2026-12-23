# Third-party sources

What is new here is under the [GNU General Public License, version 3](LICENSE). This page lists what comes from
elsewhere, and whose terms still hold for it.

## The Rust crate `aes-gcm-siv`

Copyright 2019-2026 The RustCrypto Project Developers, under the [MIT](licenses/aes-gcm-siv/LICENSE-MIT) or
[Apache-2.0](licenses/aes-gcm-siv/LICENSE-APACHE) license, as you choose.

| Files | Follow |
|:--|:--|
| `aes_gcm_siv/src` | The interface of version 0.12.1 and of the crate [`aead`](https://github.com/RustCrypto/traits) 0.6: the names, what each method does, which texts and additional data are too long (`P_MAX`, `A_MAX` and `C_MAX`), and that a buffer stays as it was on an error |
| `example/src/main.rt` | Test vectors of RFC 8452, Appendix C, as the crate's tests have them |

`tests/oracle` and `bench/rust` depend on the crate, and `cargo` downloads it. No copy of it is in this repository.

## polyval-rattle

[`gcm_siv/specs/Polyval.antt`](gcm_siv/specs/Polyval.antt) and the files of [`gcm_siv/lemmas`](gcm_siv/lemmas) other
than `Rfc8452.antt` are copied from [polyval-rattle](https://github.com/jiayaoqijia/polyval-rattle/tree/60f72c0) at commit `60f72c0`, under the GPL-3.0 too: POLYVAL of RFC 8452,
section 3, and the proof of its Appendix A. Only the module names are changed, and `Polyval.antt` keeps only the
definitions that POLYVAL needs. Each file names its source. Some came to polyval-rattle from openssl-rattle (the laws of
GHASH's product, `Times.antt`, and `Checks.antt`) and from leanVM-rattle (`Steps.antt`), which each file also names.

## openssl-rattle and aes-gcm-rattle

The packages `aes_core`, `aes_sixteen` and `ghash`, with their definitions and proofs, are copied unchanged from
[aes-gcm-rattle](https://github.com/jiayaoqijia/aes-gcm-rattle), which copied them from
[openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle/tree/43cc3746b402e8f8d1c53a0adc402b763df2dcdb/crypto)
at commit `43cc374`. Both are under the GPL-3.0 too. Their files keep their notices: the code of `aes_core` and
`ghash` is a modified port of OpenSSL's `crypto/aes/aes_core.c` and `crypto/modes/gcm128.c`, copyright The OpenSSL
Project Authors, under the [Apache License 2.0](licenses/openssl/LICENSE).

`siv_ctr` is the package `aes_ctr` of those repositories, a modified port of OpenSSL's `crypto/modes/ctr128.c`, changed
here to the counter of RFC 8452: 32 bits in little-endian order in the first four bytes of the block, where `aes_ctr`
counts in big-endian order in the last four. `siv_ctr/specs/Law.antt` follows `gcm/specs/Law.antt` of aes-gcm-rattle,
and `gcm_siv/proofs/Tags.antt` follows `gcm/proofs/Tags.antt` there.

## The definitions

The definitions follow [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) and
[NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), by the National Institute of Standards and
Technology, and [RFC 8452](https://www.rfc-editor.org/rfc/rfc8452) by Shay Gueron, Adam Langley and Yehuda Lindell.
`example/src/main.rt` has test vectors of its Appendix C. AES is by Joan Daemen and Vincent Rijmen.

## The random numbers of the tests

`tests/vector_test/src/bytes.rs` has SplitMix64, by Sebastiano Vigna, which is in the public domain.

## Needed to build

[Rattle](https://github.com/anthropics/rattle) and its standard library are under the Apache License 2.0. They aren't
part of this repository, but a program that you build contains parts of them.
