<p align="center">
  <a href="https://github.com/PQBlocks"><img src="https://pqblocks.org/assets/logo/logo-512.png" width="84" height="84" alt="PQBlocks"></a>
</p>

<h1 align="center">PostQuantumBlocks-Team</h1>

<p align="center">
  Rust release automation for <a href="https://github.com/PQBlocks"><strong>@PQBlocks</strong></a>
</p>

<p align="center">
  <a href="https://crates.io/users/PostQuantumBlocks">Published crates</a> ·
  <a href="https://docs.pqblocks.org/packages/#pkg-rust">Rust guides</a> ·
  <a href="https://pqblocks.org/algorithms/">Crypto Atlas</a> ·
  <a href="https://pqblocks.org/">Website</a>
</p>

This account publishes Rust crates maintained by [PQBlocks](https://github.com/PQBlocks). If you followed a publisher link from crates.io, you can use this page to find the source, reproduce a release check, or report a problem to the maintainers.

## Which crate fits your task?

| You have | You want to know | Start here |
| --- | --- | --- |
| A signed release manifest | Did both trusted keys authenticate these exact bytes? | [**pqblocks-verify**](https://github.com/PQBlocks/pqblocks-verify) |
| A certificate’s public key field | Which algorithm and parameter set does the subject use? | [**pqblocks-spki**](https://github.com/PQBlocks/pqblocks-spki) |
| A running Rust service | Which key exchange did this TLS connection actually use? | [**pqblocks-tls-evidence**](https://github.com/PQBlocks/pqblocks-tls-evidence) |

Each library can be used independently. All three are **developer previews** under Apache-2.0.

### Verify signed releases

[![pqblocks-verify on crates.io](https://img.shields.io/crates/v/pqblocks-verify.svg)](https://crates.io/crates/pqblocks-verify)
[![Verify API docs](https://docs.rs/pqblocks-verify/badge.svg)](https://docs.rs/pqblocks-verify/)

An updater can require both Ed25519 and ML-DSA signatures on a single DSSE release manifest. The policy returns a borrow of the bytes that passed verification. Your updater still needs to check the product, version, expiry and artifact digest.

```sh
cargo add pqblocks-verify
```

[Integration guide](https://docs.pqblocks.org/packages/rust/verify/) · [Test vectors](https://github.com/PQBlocks/pqblocks-verify/tree/main/tests) · [Trust assumptions](https://github.com/PQBlocks/pqblocks-verify/blob/main/SECURITY_NOTES.md)

### Inspect a subject public key

[![pqblocks-spki on crates.io](https://img.shields.io/crates/v/pqblocks-spki.svg)](https://crates.io/crates/pqblocks-spki)
[![SPKI API docs](https://docs.rs/pqblocks-spki/badge.svg)](https://docs.rs/pqblocks-spki/)

A certificate signed with Ed25519 can contain an ML-KEM subject key. Extract the DER `SubjectPublicKeyInfo` and inspect its identifier, role and key bytes. The parser supports `no_std` and borrows the input. Chain validation belongs to your certificate verifier.

```sh
cargo add pqblocks-spki
```

[Encoding guide](https://docs.pqblocks.org/packages/rust/spki/) · [Inventory example](https://github.com/PQBlocks/pqblocks-spki/blob/main/examples/inventory.rs) · [OpenSSL comparisons](https://github.com/PQBlocks/pqblocks-spki/blob/main/VERIFICATION_REPORT.md)

### Observe a TLS connection

[![pqblocks-tls-evidence on crates.io](https://img.shields.io/crates/v/pqblocks-tls-evidence.svg)](https://crates.io/crates/pqblocks-tls-evidence)
[![TLS Evidence API docs](https://docs.rs/pqblocks-tls-evidence/badge.svg)](https://docs.rs/pqblocks-tls-evidence/)

A client can offer a hybrid group and still negotiate classical X25519. Capture the completed local rustls handshake to record the selected group. If the connection reports no group, the library keeps that observation separate from an unfamiliar group code.

```sh
cargo add pqblocks-tls-evidence
```

[Handshake guide](https://docs.pqblocks.org/packages/rust/tls-evidence/) · [Fallback example](https://github.com/PQBlocks/pqblocks-tls-evidence/blob/main/examples/fallback.rs) · [Resumption example](https://github.com/PQBlocks/pqblocks-tls-evidence/blob/main/examples/resumption.rs)

## Reproduce a release check

The following example checks out the first Verify release and runs its tests and release example. It uses bundled public fixtures. You do not need a signing key.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/PQBlocks/pqblocks-verify.git
cd pqblocks-verify
cargo test --locked
cargo run --locked --example release
```

The example verifies a 12-byte payload, then removes the Ed25519 signature. The second check must reject the incomplete pair. See the [versioned verification report](https://github.com/PQBlocks/pqblocks-verify/blob/v0.1.0/VERIFICATION_REPORT.md) for the full set of expected decisions and the limits of the tests.

## Contact the maintainers

- **Bug reports and feature requests** belong in the relevant [PQBlocks repository](https://github.com/orgs/PQBlocks/repositories). Include the crate version, Rust version, target platform and a minimal example.
- **Security reports** should follow the [private disclosure process](https://github.com/PQBlocks/.github/blob/main/SECURITY.md). Keep private keys and confidential artifacts out of public issues.
- **Contributions** are welcome through the [contributing guide](https://github.com/PQBlocks/.github/blob/main/CONTRIBUTING.md). If you change an accepted input, include an example that should pass and one that should fail.
