<p align="center">
  <img src="docs/logo.svg" width="112" alt="" />
</p>

<h1 align="center">aes-gcm-siv-rattle</h1>

<p align="center">
  <strong>The authenticated cipher AES-GCM-SIV, proved correct</strong>
  <br />
  The Rust crate <a href="https://github.com/RustCrypto/AEADs/tree/master/aes-gcm-siv"><code>aes-gcm-siv</code></a>, rewritten in <a href="https://github.com/anthropics/rattle">Rattle</a>
</p>

<p align="center">
  <a href="#formal-verification"><img src="https://img.shields.io/badge/proofs-machine--checked-brightgreen" alt="proofs: machine-checked" /></a>
  <img src="https://img.shields.io/badge/unsafe-none-brightgreen" alt="unsafe: none" />
  <img src="https://img.shields.io/badge/axioms-none-brightgreen" alt="axioms: none" />
  <a href="#tests"><img src="https://img.shields.io/badge/tested%20against%20aes--gcm--siv%200.12.1-7%2C236%20cases-blue" alt="tested against aes-gcm-siv 0.12.1: 7,236 cases" /></a>
  <a href="#security"><img src="https://img.shields.io/badge/status-research%2C%20unaudited-orange" alt="status: research, unaudited" /></a>
</p>

<p align="center">
  <a href="https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56"><img src="https://img.shields.io/badge/Rattle-3237c1496-blue?logo=anthropic&amp;logoColor=white" alt="Rattle: 3237c1496" /></a>
  <a href="https://github.com/RustCrypto/AEADs/tree/master/aes-gcm-siv"><img src="https://img.shields.io/badge/port%20of-aes--gcm--siv-dea584?logo=rust&amp;logoColor=white" alt="port of: aes-gcm-siv" /></a>
  <img src="https://img.shields.io/badge/platform-x86--64%20Linux-555555?logo=linux&amp;logoColor=white" alt="platform: x86-64 Linux" />
  <a href="#use-it-with-an-ai-model"><img src="https://img.shields.io/badge/AI%20skill-included-d97757?logo=claude&amp;logoColor=white" alt="AI skill: included" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-a42e2b?logo=gnu&amp;logoColor=white" alt="license: GPL-3.0" /></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> &middot;
  <a href="#formal-verification">Formal verification</a> &middot;
  <a href="#what-it-took">What it took</a> &middot;
  <a href="#design">Design</a> &middot;
  <a href="#api">API</a> &middot;
  <a href="#tests">Tests</a> &middot;
  <a href="#benchmarks">Benchmarks</a> &middot;
  <a href="#use-it-with-an-ai-model">AI skill</a> &middot;
  <a href="#faq">FAQ</a>
</p>

---

> [!WARNING]
> **This is a research project, and it isn't ready for production.** Rattle is itself a research preview, and
> nobody has audited this code for security. The interface may change without notice.

> [!IMPORTANT]
> **Proved:** everything here, against RFC 8452. The tag is the one with RFC 8452's own definition of POLYVAL, in
> section 3: the code computes POLYVAL through GHASH, as Appendix A allows, and a lemma proves the two the same.
> **Not proved or measured:** that its timing gives nothing away, or how
> hard the cipher is to break.
> **Limits:** keys stay in memory after use, since nothing erases them, and it is 7 to 35 times slower than the Rust
> crate, which uses the processor's AES instructions.
> **Missing:** the traits of the crate `aead`, `AesGcmSiv` with other block ciphers, and making keys and nonces at
> random. The [whole list](#what-is-missing) is below.

AES-GCM-SIV, from RFC 8452, seals a message with a secret key of 16 or 32 bytes and a nonce of 12. For each message it
derives two keys from the key and the nonce. With the first it computes POLYVAL of the additional data and the text,
and encrypts that into the tag of 16 bytes; with the second it encrypts the text in counter mode, starting from the
tag. Because the tag comes first, a nonce that is used twice gives away only whether the two messages were the same,
which is why it is called nonce-misuse resistant. Opening decrypts, computes the tag of the result, and refuses the
message if that differs.

```rust
use aes_gcm_siv::Aes256GcmSiv;

let key = [7u8; 32]; // a real one has to be random and secret
let nonce = [9u8; 12]; // a nonce used twice gives away only that the two messages are the same
let cipher = Aes256GcmSiv::new(&key);

// The encrypted text, and then the tag
let sealed = cipher.encrypt_payload(&nonce, b"attack at dawn", b"header").unwrap();
let opened = cipher.decrypt_payload(&nonce, &sealed, b"header").unwrap();
assert!(opened.as_slice() == b"attack at dawn");

// One bit changed, and the message is refused. The text stays as it was.
let mut text = *b"attack at dawn";
let tag = cipher.encrypt_in_place_detached(&nonce, b"header", &mut text).unwrap();
let mut changed = text;
changed[3] ^= 1;
assert!(cipher.decrypt_in_place_detached(&nonce, b"header", &mut changed, &tag).is_err());
assert!(cipher.decrypt_in_place_detached(&nonce, b"header", &mut text, &tag).is_ok());
assert!(text == *b"attack at dawn");
```

This is the function `readme` of [`example/src/main.rt`](example/src/main.rt), and `bazel run //example` runs it.

| Claim | Basis |
|:--|:--|
| Sealing gives the ciphertext and the tag of AEAD_AES_128_GCM_SIV and AEAD_AES_256_GCM_SIV in RFC 8452, with the AES of FIPS 197, for every key, nonce, additional data and text that are short enough | **Proved** |
| Opening gives back what was sealed | **Proved** |
| Opening accepts only a message that is exactly the sealing of what it returns, under that key, nonce and additional data. Any other message is refused, and a buffer that is opened in place stays as it was | **Proved** |
| Nothing reads or writes memory that it shouldn't, nothing panics, and every call ends | **Proved**, for every input |
| It gives the same results as the Rust crate, in 7,236 cases with altered messages | **Tested** |
| It is 7 to 35 times slower than the Rust crate, which uses the processor's AES and carry-less multiply instructions | **Measured**, on one machine |
| AES and POLYVAL are hard to break, and the time doesn't depend on the key or the text | **No claim** |

**Related work.** [aes-gcm-rattle](https://github.com/jiayaoqijia/aes-gcm-rattle), of the same authors, proves AES-GCM
with the interface of the Rust crate `aes-gcm`. This library takes its AES and GHASH packages, which come from
[openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle/tree/43cc3746b402e8f8d1c53a0adc402b763df2dcdb/crypto/aes_gcm)
([THIRD_PARTY.md](THIRD_PARTY.md)).

## Features

- `Aes128GcmSiv` and `Aes256GcmSiv`, with the methods of the crate: into a new vector, in place in a vector, and in
  place with the tag apart.
- Texts and additional data of up to 2^36 bytes, as in the crate and the RFC.
- On every error the buffer stays as it was. In particular a buffer that decrypted with a wrong tag is encrypted again.
- POLYVAL is computed with GHASH, as Appendix A of the RFC allows. AES works on 16 blocks at a time, bit by bit in AVX2
  vectors and without tables.
- No `unsafe`, no axioms, and no part that is only tested.

## Quickstart

You need x86-64 Linux with AVX2, gcc, Python 3, [Rust](https://rustup.rs) with `cargo`, and
[Bazelisk](https://bazel.build/install/bazelisk), installed as `bazel`. Rattle has no package manager and no binary
release, so build its compiler from source first. That takes four to six hours, needs 32 GiB of memory, and has to be
done once. Rattle's
[README](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source)
says more. Then check every proof, run the example, and compare with the Rust crate:

```bash
# Rattle, at the commit that this repository is proved with, and this repository beside it
git clone https://github.com/anthropics/rattle.git
git -C rattle checkout 3237c1496
(cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
(cd rattle/rattle && ./bootstrap.sh)
git clone https://github.com/jiayaoqijia/aes-gcm-siv-rattle.git
cd aes-gcm-siv-rattle

# Every proof, and the example
bazel build //...
bazel run //example

# Write the test cases with the Rust crate, and replay them with the proved program
mkdir -p tests/vectors
(cd tests/oracle && cargo run --release -- ../vectors/aes-gcm-siv.txt)
bazel run //tests/vector_test -- $PWD/tests/vectors/aes-gcm-siv.txt
```

The first build also checks the proofs of Rattle's standard library, which takes about half an hour on 8 cores. This
library's own proofs take a few minutes.

### In your own project

Add both modules to your `MODULE.bazel`, with the paths of your checkouts:

```starlark
bazel_dep(name = "rattle")
local_path_override(module_name = "rattle", path = "../rattle/rattle")

bazel_dep(name = "aes_gcm_siv_rattle")
local_path_override(module_name = "aes_gcm_siv_rattle", path = "../aes-gcm-siv-rattle")
```

and depend on the library in your `BUILD.bazel`:

```starlark
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "app",
    deps = [
        "@rattle//library/std",
        "@aes_gcm_siv_rattle//aes_gcm_siv",
    ],
)
```

## Formal verification

`bazel build` checks the proof of every contract, and makes no executable if one fails. The contracts rest on
definitions on lists of numbers, which follow the standards:

| Definition | Follows |
|:--|:--|
| [`aes_core/specs/Fips.antt`](aes_core/specs/Fips.antt) | AES, sections 5.1 and 5.2 of [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final) |
| [`ghash/specs/Nist.antt`](ghash/specs/Nist.antt) | GHASH, section 6.4 of [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) |
| [`siv_ctr/specs/Rfc.antt`](siv_ctr/specs/Rfc.antt) | The counter mode of [RFC 8452](https://www.rfc-editor.org/rfc/rfc8452), with its counter of 32 bits in little-endian order |
| [`gcm_siv/specs/Rfc.antt`](gcm_siv/specs/Rfc.antt) | POLYVAL by Appendix A, the derived keys, sealing and opening of sections 4 and 5 of RFC 8452 |
| [`gcm_siv/specs/Polyval.antt`](gcm_siv/specs/Polyval.antt) | POLYVAL by section 3 of RFC 8452, with its own product dot(a, b) = a × b × x⁻¹²⁸ |
| [`aes_gcm_siv/specs/Crate.antt`](aes_gcm_siv/specs/Crate.antt) | What the crate's methods give: the sealed message, and its opening |

The core of the RFC fits in a few lines. `K` is the key-generating key and `N` the nonce:

```
polyval H X   = byte_reverse (ghash (mulX_GHASH (byte_reverse H)) (reversed (length X / 16) X))
mac_key K N   = derived (encrypt K) N 0 2
enc_key K N   = derived (encrypt K) N 2 (length K / 8)
tag K N A P   = encrypt (enc_key K N) (masked (polyval (mac_key K N) (pad A ++ pad P ++ length_block A P)) N)
crypt K N T X = ctr (encrypt (enc_key K N)) (counter_block T) X

seal K N A P = crypt K N (tag K N A P) P ++ tag K N A P
opened K N A C T = cond (same T (tag K N A (crypt K N T C))) (some (crypt K N T C)) none
```

```mermaid
flowchart LR
    src["<b>src</b><br/>code with contracts"] --> rattle["<b>rattle</b><br/>the compiler"]
    specs["<b>specs</b><br/>the definitions of FIPS 197,<br/>SP 800-38D and RFC 8452"] --> rattle
    rattle --> goals["proof goals"]
    goals --> antt{"<b>AnTT</b><br/>the proof checker"}
    proofs["<b>proofs</b><br/>answers to the goals"] --> antt
    antt -- "each goal is proved" --> exe["x86-64 executable"]
    antt -- "a goal is open" --> stop["no executable"]
    classDef good fill:#d3f9d8,stroke:#2b8a3e,color:#1b1b1b
    classDef bad fill:#ffe3e3,stroke:#c92a2a,color:#1b1b1b
    class exe good
    class stop bad
```

### What is proved

For both ciphers, with `K` the key and `N` the nonce:

| Method | Promise |
|:--|:--|
| `new` | A cipher with this key |
| `encrypt`, `encrypt_payload` | `Ok (seal K N aad text)` if `fits_seal text aad`, and an error otherwise. `encrypt` has no additional data |
| `decrypt`, `decrypt_payload` | `Ok` of the plaintext if `unseal` gives one, and an error otherwise. And: if it gives `Ok p`, the message is `seal K N aad p` |
| `encrypt_in_place` | The vector becomes `seal K N aad text`; on an error it stays as it was |
| `decrypt_in_place` | The vector becomes what `unseal` gives; on an error it stays as it was. And: if it succeeds, the old vector is the sealing of the new one |
| `encrypt_in_place_detached` | The buffer becomes the ciphertext, and the tag is returned |
| `decrypt_in_place_detached` | The buffer becomes the plaintext if the tag is the tag of that plaintext, and stays as it was otherwise. And: if it succeeds, the old buffer and the tag are the sealing of the new buffer |

Nothing else in these functions panics, and every call ends.
[`aes_gcm_siv/specs/Lemmas.antt`](aes_gcm_siv/specs/Lemmas.antt) proves for callers that what is sealed opens
(`unseal-seal`), and that AES with a key of 16 or 32 bytes gives blocks of 16 bytes. [`example`](example) uses the first in a proof, and checks test vectors of Appendix C of the RFC when it
runs.

### What the proofs rest on

> [!NOTE]
> Formal verification is never absolute. It moves the trust from the code to a smaller set of things.

- **The definitions and the contracts.** A proof shows that the code does what they say, not that they say what you
  want. They are the part to review: the contracts in [`aes_gcm_siv/src`](aes_gcm_siv/src), and the definitions
  above. POLYVAL is defined through GHASH, as Appendix A of the RFC does, and
  [`gcm_siv/lemmas/Rfc8452.antt`](gcm_siv/lemmas/Rfc8452.antt) proves that this is POLYVAL by the RFC's own
  definition in section 3, for a key of 16 bytes: so the definitions to review are those of the RFC itself.
- **Rattle.** The proof is as good as AnTT's checker, the front end that reads the source, the contracts of the
  standard library, and the model of the processor and of Linux. Rattle's
  [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)
  lists these, with the holes that are known.
- **The whole program.** Rattle gives its guarantee to an executable, and the contracts of a library hold in one that
  it has verified. [`tests/vector_test`](tests/vector_test) is such a program.

"Only a sealed message opens" is a statement about the definitions, not about cryptography. It says that whatever
`decrypt` accepts is exactly what `encrypt` would give for the returned text. Whether somebody without the key can
make such a message is the question of the security of AES-GCM-SIV, which is not proved here.

The proofs say nothing about how long a call takes, and so nothing about attacks that measure it. In the source, AES
has no tables, GHASH looks up its products inside vector registers, and branches and memory accesses depend only on
lengths and on whether the tag is right. That was neither proved nor measured for the program that comes out, and a
compiler may add branches. The proofs also don't say that a key is gone from memory after use. A program can still
end because it has no stack or heap left.

[SOUNDNESS.md](SOUNDNESS.md) has the whole list.

## What it took

Lines, without comments and blank ones:

| Package | Code | Contracts and specification | Proofs |
|:--|--:|--:|--:|
| `aes_gcm_siv` | 181 | 224 | 474 |
| `gcm_siv` | 157 | 137 | 422 |
| `siv_ctr` | 46 | 100 | 342 |
| `ghash` | 211 | 125 | 1,756 |
| `aes_core` | 334 | 255 | 1,998 |
| `aes_sixteen` | 372 | 124 | 1,239 |
| All | 1,301 | 965 | 6,231 |

The packages `aes_core`, `aes_sixteen` and `ghash` come from openssl-rattle, through aes-gcm-rattle, and `siv_ctr` is
its counter mode with the counter of the RFC. New here are `gcm_siv` and `aes_gcm_siv`. Most of the new proofs are
about POLYVAL: that reversing the bytes of each block, GHASH with a shifted key, and reversing again gives what the RFC
defines, also for the padded last block.

## Design

```mermaid
flowchart LR
    key["key, nonce"] --> derive["<b>derive</b><br/>AES of the key on<br/>counter ‖ nonce"]
    derive --> mac["mac key"]
    derive --> enc["encryption key"]
    msg["aad, text"] --> pv["<b>POLYVAL</b><br/>by GHASH,<br/>8 blocks at a time"]
    mac --> pv
    pv --> tag["tag = AES(masked POLYVAL ⊕ nonce)"]
    enc --> tag
    tag --> ctr["<b>AES in counter mode</b><br/>from the tag,<br/>16 blocks at a time"]
    enc --> ctr
    ctr --> out["ciphertext ++ tag"]
    tag --> out
    classDef step fill:#d0ebff,stroke:#1971c2,color:#1b1b1b
    classDef done fill:#d3f9d8,stroke:#2b8a3e,color:#1b1b1b
    class derive,pv,tag,ctr step
    class out done
```

A cipher keeps its key and the expanded key. Its invariant says that they belong together, and so each method can
name the key alone in its contract. Each message derives its own two keys, which is why sealing a short message takes
longer than with AES-GCM. All methods call `SIV_seal` and `SIV_open` of the package `gcm_siv`. Opening has to decrypt
before it can check the tag. It compares all 16 bytes whatever they are, and if the tag is wrong it encrypts the text
again, so the buffer is what it was. To open a vector in place, its last 16 bytes are cut off as the tag; if the tag is
wrong, they are appended again.

## API

| Part | Available |
|:--|:--|
| `Aes128GcmSiv`, `Aes256GcmSiv` | `new`, `encrypt`, `encrypt_payload`, `decrypt`, `decrypt_payload`, `encrypt_in_place`, `decrypt_in_place`, `encrypt_in_place_detached`, `decrypt_in_place_detached` |
| `Error` | A message was refused, or a text or the additional data is too long |

### What is missing

- `AesGcmSiv` with other block ciphers.
- The traits of the crate `aead` (`Aead`, `AeadInOut`, `KeyInit`), the type `Payload`, `Buffer` for other types than
  `Vec<u8>`, and the methods with two buffers (`_inout`).
- Making keys and nonces at random (`generate`, the features `getrandom` and `rand_core`), and erasing keys with
  `zeroize`.

### What differs

- The methods belong to the ciphers, and not to traits, so no trait has to be imported. Keys and nonces are arrays.
- The crate's `encrypt(&nonce, Payload { msg, aad })` is `encrypt_payload(&nonce, msg, aad)` here, and its
  `encrypt(&nonce, msg)` is `encrypt(&nonce, msg)`. The same holds for `decrypt`.
- The program needs AVX2, as every Rattle program does. The crate uses AES-NI and PCLMULQDQ where the processor has
  them, and this library uses neither.

## Use it with an AI model

[`skills/aes-gcm-siv-rattle`](skills/aes-gcm-siv-rattle/SKILL.md) is a skill for Claude Code and other tools
that read [Agent Skills](https://agentskills.io). It tells the model how to add the library to a project, what each
method promises, and how to use that in a proof. In Claude Code:

```
/plugin marketplace add jiayaoqijia/aes-gcm-siv-rattle
/plugin install aes-gcm-siv-rattle@aes-gcm-siv-rattle
```

Or copy the folder into your tool's folder of skills:

```bash
cp -r skills/aes-gcm-siv-rattle ~/.claude/skills/
```

Then ask for what you need, for example:

> Encrypt these configuration files with AES-256-GCM-SIV, with the file's path as additional data, and prove that
> reading a file back gives what was written.

Rattle's own [two skills](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/skills)
help with the language and its proofs, so install them too.

## Layout

| Folder | Contents |
|:--|:--|
| [`aes_gcm_siv`](aes_gcm_siv) | The interface of the crate, with its contracts, definitions and proofs |
| [`gcm_siv`](gcm_siv) | AES-GCM-SIV of RFC 8452: the derived keys, POLYVAL, sealing and opening |
| [`siv_ctr`](siv_ctr) | AES in the counter mode of the RFC |
| [`ghash`](ghash) | GHASH, on which POLYVAL is built |
| [`aes_core`](aes_core) | AES on one block, and its key schedule |
| [`aes_sixteen`](aes_sixteen) | AES on 16 blocks at a time |
| [`example`](example) | A small program with a contract and its proof, to start from |
| [`skills`](skills) | The [skill for AI models](#use-it-with-an-ai-model) |
| [`tests/oracle`](tests/oracle) | A Rust program that writes test cases with the Rust crate |
| [`tests/vector_test`](tests/vector_test) | The proved program that replays them |
| [`bench`](bench) | The benchmarks, here and in Rust |

Each package has `src` for the code, `specs` for the definitions and `proofs` for the proofs.

## Tests

The proved program replays 7,236 cases, and compares what it gets with what the Rust crate 0.12.1 gave. A case has a
seed for the key and the nonce, a text, additional data, and two numbers, one for `Aes128GcmSiv` and one for
`Aes256GcmSiv`. Each number covers the sealed message, its opening, and the openings of altered messages: one bit
changed in the text or the tag, a message cut short, other additional data, another nonce and another key. A third of
the cases each use the methods into a vector, in place in a vector, and with the tag apart. The lengths are all up to
600, 4,095 to 4,097, 16 KiB, 1 MiB and 3 bytes, and 600 random ones up to 16 KiB. The additional data has up to 5,000
bytes. [`example`](example) also checks test vectors of Appendix C of RFC 8452, among them one whose counter wraps
around. The [quickstart](#quickstart) has the commands.

<details>
<summary><b>Seventeen planted bugs, and the build refused each of them</b></summary>

A contract can be proved and still say too little. As a check on that, these bugs were planted one at a time:

- `SIV_seal` refuses a text of exactly 2^36 bytes
- `SIV_open` leaves the text decrypted when the tag is wrong
- `SIV_open` accepts a wrong tag
- `counter_block` sets bit 126 and not bit 127
- `derive` takes the mac key from blocks 1 and 2
- `derive` swaps the halves of a 256-bit encryption key
- `half` keeps the last 8 bytes of the block
- `tag` doesn't clear the top bit
- `tag` swaps the two lengths
- `reverse_into` doesn't reverse the last block
- `same` looks at 15 bytes
- the counter carries into the fifth byte
- `seal_in_place` appends the tag twice
- `Aes128GcmSiv::new` keeps a key of zeros
- `Aes256GcmSiv::encrypt_payload` swaps the text and the additional data
- `Aes128GcmSiv::decrypt_payload` forgets the additional data
- `Aes256GcmSiv::decrypt_in_place_detached` forgets the additional data

Some proofs name the steps of the code, so a build also refuses a change there that does no harm. Each bug was
therefore read against its contract too, and breaks it.

</details>

## Benchmarks

The lower the better. `Rust` is `aes-gcm-siv` 0.12.1, compiled by rustc 1.97 with LTO. It looks for the processor's
AES and carry-less multiply instructions when it runs, and uses them. The last column lets the rest of the Rust program
use AVX2 too, as Rattle always does.

| What | This crate | Rust | Rust with AVX2 |
|:--|--:|--:|--:|
| `encrypt_in_place_detached`, 16 bytes | 15.0 µs | 435 ns | **409 ns** |
| `encrypt_in_place_detached`, 64 bytes | 15.0 µs | 418 ns | **414 ns** |
| `encrypt_in_place_detached`, 256 bytes | 15.5 µs | 532 ns | **527 ns** |
| `encrypt_in_place_detached`, 1 KiB | 18.1 µs | 974 ns | **958 ns** |
| `encrypt_in_place_detached`, 1,500 bytes | 19.9 µs | 1.68 µs | **1.26 µs** |
| `encrypt_in_place_detached`, 16 KiB | 73.1 µs | 11.1 µs | **9.51 µs** |
| `decrypt_in_place_detached`, refusing 1,500 bytes | 24.0 µs | 1.89 µs | **1.83 µs** |
| `encrypt_payload`, 1,500 bytes | 20.1 µs | 1.38 µs | **1.35 µs** |
| `decrypt_payload`, 1,500 bytes | 20.8 µs | 1.34 µs | **1.32 µs** |
| `Aes128GcmSiv`, 1,500 bytes | 13.5 µs | 1.04 µs | **999 ns** |
| `Aes128GcmSiv`, 16 KiB | 57.3 µs | 8.17 µs | **7.66 µs** |
| `new`, `Aes256GcmSiv` | 1.55 µs | 166 ns | **164 ns** |

The rows are `Aes256GcmSiv` unless they say otherwise. The cipher is made once, and each call uses it. Each message
then derives its own AES key and hash key, which here takes about 14 µs: the key schedule for 16 blocks at a time, and
the tables of GHASH. That is why short messages are 35 times slower than in Rust, and 16 KiB only 7 times. AES works
on 16 blocks at a time, bit by bit in AVX2 vectors, and GHASH on 8 blocks at a time, as openssl-rattle has them: Rattle
has no AES or carry-less multiply instructions yet.

These are the best of 27 runs on a shared cloud machine (Intel Xeon at 2.2 GHz), so small differences mean little.
`bazel run //bench` and `cargo run --release` in `bench/rust` time the same source.

## FAQ

### Which nonce do I take?

One that comes only once with the same key, if you can. With AES-GCM-SIV a nonce that comes twice shows whoever sees
both messages whether they, and their additional data, were the same, and nothing more. The RFC suggests random
nonces, and gives limits on how many messages one key may seal. Nothing here checks them.

### What does "an altered message is refused" mean here?

`decrypt` gives a plaintext only if the message is exactly the sealing of that plaintext, with this key, nonce and
additional data. A message with a changed byte, a cut message, or one with other additional data is refused unless it
happens to be such a sealing too. That would mean a forged tag, which AES-GCM-SIV makes very unlikely, but which isn't
proved impossible: no proof here is about cryptography.

### How long may a text be?

At most 2^36 bytes, 64 GiB, and additional data too, as in the crate and the RFC.

### Why is it slower than the Rust crate?

The crate uses the processor's instructions for AES and for the multiplication in POLYVAL. Rattle has no way to call
them yet, so AES works bit by bit in vectors here, and GHASH looks up products in tables. Each message also makes its
own AES key, which takes longer without those instructions.

### Is it ready for production?

No. Rattle is a research preview, and this code has had no security audit and has no users yet.

### Can I use it from Rust or C?

No. Rattle looks like Rust, but it's a language of its own, and there is no C interface. Use `aes-gcm-siv` there.

### Do I have to read the proofs?

No. Each build checks them, and refuses a proof with a hole or with an axiom that the build file doesn't list. None
is listed here. Read the contracts in `src` and the definitions in `specs`.

### What happens if I change the code?

The build fails until the proofs fit again. `bazel run //aes_gcm_siv:aes_gcm_siv.dev` is faster than a build and lists
the goals that are open, but it gives no verdict.

### Why is there no CI badge?

There is no CI. Checking the proofs needs a large machine, so each version is built and tested on a Linux machine
before it is pushed.

## Security

Nobody has audited this code. If you think that you have found a security bug, please report it
[privately](https://github.com/jiayaoqijia/aes-gcm-siv-rattle/security/advisories/new), and not in a public issue.
[SECURITY.md](SECURITY.md) says what counts as one. A contract that is proved but says the wrong thing does.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) says what a change needs.

## License and credits

aes-gcm-siv-rattle is free software under the [GNU General Public License, version 3](LICENSE). You may use, study,
change and share it. If you distribute a program that contains it, that program has to be under a compatible license,
with its source.

AES is by Joan Daemen and Vincent Rijmen, and AES-GCM-SIV by Shay Gueron, Adam Langley and Yehuda Lindell. The
interface follows [`aes-gcm-siv`](https://github.com/RustCrypto/AEADs/tree/master/aes-gcm-siv), copyright 2019-2026 The
RustCrypto Project Developers, which is under the MIT or Apache-2.0 license, as you choose. The packages `aes_core`,
`aes_sixteen` and `ghash`, and the counter mode that `siv_ctr` changes, come from
[openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle/tree/43cc3746b402e8f8d1c53a0adc402b763df2dcdb), whose
code follows OpenSSL (Apache License 2.0). [THIRD_PARTY.md](THIRD_PARTY.md) says what comes from where.

The layout of this page follows [mlkem-native](https://github.com/pq-code-package/mlkem-native) and
[ETH2030](https://github.com/alt-research/eth2030).
