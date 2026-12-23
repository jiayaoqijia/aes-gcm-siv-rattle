---
name: aes-gcm-siv-rattle
description: "Use aes-gcm-siv-rattle, the proved authenticated cipher AES-GCM-SIV (RFC 8452, with AES of FIPS 197) for Rattle. Use when Rattle code (.rt files) seals or opens messages with a nonce-misuse resistant cipher, uses `Aes128GcmSiv` or `Aes256GcmSiv`, when porting Rust code that uses the `aes-gcm-siv` crate, or when a proof has to say what a sealed message is or that an altered one is refused."
license: GPL-3.0-only
---

# aes-gcm-siv-rattle

AES-GCM-SIV of RFC 8452 with the AES of FIPS 197, nonces of 12 bytes and tags of 16, with the methods of the Rust
crate `aes-gcm-siv`. Their contracts are proved from the standards' definitions, so your own proofs can build on them.

## Set up

Rattle builds on x86-64 Linux only. On another system, work in a Linux machine that has a built checkout of
[Rattle](https://github.com/anthropics/rattle). This library is proved with Rattle's commit `3237c1496`.

1. Look for a checkout of `aes-gcm-siv-rattle`. If there is none, clone
   `https://github.com/jiayaoqijia/aes-gcm-siv-rattle.git` beside the project.
2. Add this to the project's `MODULE.bazel`, with the real paths. Every module has to use the same `rattle`.

   ```starlark
   bazel_dep(name = "rattle")
   local_path_override(module_name = "rattle", path = "../rattle/rattle")

   bazel_dep(name = "aes_gcm_siv_rattle")
   local_path_override(module_name = "aes_gcm_siv_rattle", path = "../aes-gcm-siv-rattle")
   ```

3. Add `"@aes_gcm_siv_rattle//aes_gcm_siv"` to the `deps` of the target in `BUILD.bazel`, beside
   `"@rattle//library/std"`.

[`example`](../../example) is a whole program with a contract and its proof. Copy from it, since every build of the
library checks it.

## Before you use it

Tell the user about these, if they matter for the task:

- **A nonce used twice with the same key shows whether the two messages were the same.** Nothing worse happens, but
  nothing checks it either. The RFC gives limits on how many messages one key may seal.
- **"Only a sealed message opens" is about the definitions.** It doesn't prove that a tag is hard to forge.
- **Nothing is proved or measured about time, and keys aren't erased.** Nobody has audited the code.

## Call it

```rattle
use aes_gcm_siv::{Aes128GcmSiv, Aes256GcmSiv, Error};

let cipher = Aes256GcmSiv::new(&key);                           // key: [u8; 32]; Aes128GcmSiv takes [u8; 16]
let sealed = cipher.encrypt_payload(&nonce, text, aad)?;        // nonce: [u8; 12]; ciphertext ++ tag
let text = cipher.decrypt_payload(&nonce, &sealed, aad)?;       // Err(Error) if anything was changed
let sealed = cipher.encrypt(&nonce, text)?;                     // no additional data

cipher.encrypt_in_place(&nonce, aad, &mut vec)?;                // vec: Vec<u8>, gets the tag appended
cipher.decrypt_in_place(&nonce, aad, &mut vec)?;                // unchanged on an error
let tag = cipher.encrypt_in_place_detached(&nonce, aad, &mut buf)?;     // buf: &mut [u8]
cipher.decrypt_in_place_detached(&nonce, aad, &mut buf, &tag)?;
```

- The crate's `encrypt(&nonce, Payload { msg, aad })` is `encrypt_payload(&nonce, msg, aad)` here.
- A text or additional data of more than 2^36 bytes is refused with `Err(Error)`.
- Each message derives its own AES key, so short messages cost more than with AES-GCM.
- The methods belong to the types, so no trait has to be imported.

## Prove with it

`Rattle.aes_gcm_siv.specs` has the definitions, on lists of bytes. A contract sees a cipher as its key.

| Word | Meaning |
|:--|:--|
| `seal key nonce aad text` | The ciphertext and then the tag, as `encrypt` gives them |
| `unseal key nonce aad sealed` | `some text` if the message opens, else `none` |
| `tag key nonce aad text` | The tag of RFC 8452, section 4 |
| `crypt key nonce tag text` | The counter mode from that tag, which encrypts and decrypts |
| `opened key nonce aad ciphertext tag` | `some text` if the tag is right, section 5 |
| `fits_seal text aad` | `true` if the text and `aad` have at most 2^36 bytes each |
| `fits_open ciphertext aad` | `true` if the ciphertext has at most 2^36 + 16 bytes, and `aad` at most 2^36 |
| `KeySize key` | The key has 16 or 32 bytes |

| After | The fact is |
|:--|:--|
| `Aes256GcmSiv::new(&key)` | `result ≡ key.now` |
| `c.encrypt_payload(&n, text, aad)` | `sealed`: if `fits_seal text aad ≡ true`, `result ≡ Ok (seal c n aad text)`. `refused`: otherwise `Err` |
| `c.decrypt_payload(&n, sealed, aad)` | `opened`: `elim (unseal c n aad sealed) [ some p ↦ result ≡ Ok p ∣ none ↦ result ≡ Err _ ]`. `authentic`: `result ≡ Ok p → sealed ≡ seal c n aad p` |
| `c.decrypt_in_place_detached(&n, aad, buf, &t)` | `authentic`: on `Ok`, the old buffer is `crypt c n t` of the new one, and `t ≡ tag c n aad` of the new one |

`Rattle.aes_gcm_siv.specs.Lemmas` has the laws that callers need:

| Lemma | Says |
|:--|:--|
| `unseal-seal key nonce aad text size fits` | What was sealed opens to the text |
| `encrypt-length key size x` | AES with a key of 16 or 32 bytes gives 16 bytes |
| `length-tag`, `crypt-twice` | A tag has 16 bytes, and `crypt` with the same tag undoes itself |

`Rattle.gcm_siv.specs.Lemmas.Rfc8452` ties the definitions to RFC 8452's own POLYVAL of section 3, in
`Rattle.gcm_siv.specs.Polyval`:

| Lemma | Says |
|:--|:--|
| `polyval-is-rfc8452 H X size bytes_H bytes_X` | `polyval H X`, through GHASH as Appendix A does, is section 3's POLYVAL, for 16 key bytes |
| `tag-is-rfc8452 K N A P size bytes_H bytes_X` | The tag is the one with section 3's POLYVAL |

`size` is a `KeySize`: for an array key of 32 bytes, `inr` of its length, which the facts `ranges` give.
[`example/proofs/Lib.antt`](../../example/proofs/Lib.antt) proves that sealing and then opening gives the text back,
with `unseal-seal`. To use `opened`, show what `unseal` gives, and then split on it with a lemma by clauses, as
`opened-is` there does.

## Check your work

- `bazel run //PACKAGE:NAME.dev` lists open goals in seconds to minutes, but gives no verdict. Only `bazel build` with
  exit status 0 does.
- The first build also checks Rattle's standard library, which takes about half an hour on 8 cores.
- If a goal stays open, strengthen an invariant or add a lemma. Don't weaken a contract, and don't use `unproved`,
  `proved = False` or an axiom, because then the proof says nothing.
- Rattle's own `rattle` and `antt` skills explain contracts, invariants and tactics.

## License

The library is under GPL-3.0. Tell the user if their project isn't under a compatible license, because a program that
contains the library can then not be distributed.
