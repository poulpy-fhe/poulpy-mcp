---
name: poulpy-fhe
description: Build, explain or debug code that computes on encrypted data with Poulpy, the Rust fully homomorphic encryption (FHE) library. Use when the user wants to compute on encrypted data or implement FHE in Rust (CKKS, binary FHE, bootstrapping, encrypted ML inference, encrypted matrices), or works with poulpy-* crates.
---

# Building with Poulpy

The `poulpy` connector of this plugin serves Poulpy's documentation, its maintained examples and its benchmark records, all pinned to one source revision. Poulpy's API changes between releases and the former `poulpy-schemes` crate is replaced by `poulpy-bin-fhe`, so take types, calls and commands from these sources, not from recall.

## 1. Check the fit and choose a scheme

- Establish who holds the secret key, what the evaluating party sees, and which computation runs encrypted. `read_poulpy_doc` with `concepts` explains the client and evaluator roles; `capabilities` lists what Poulpy implements.
- CKKS computes approximately on vectors of real or complex numbers: statistics, ML inference, signal processing, matrices. Binary FHE computes exactly on encrypted bits and integers: comparisons, maximum, branching logic. Read `ckks` or `binary-fhe` for the chosen scheme.
- State the limits that matter for the request: CKKS results are approximate, deep computations need bootstrapping, and every operation costs far more than in the clear. Quote costs from `get_poulpy_benchmarks`.

## 2. Start from a maintained example

- `get_poulpy_example` with no name lists the examples. Start from the closest one and keep its parameter setup, key generation and decryption check while adapting the computation.
- Use the source revision and run command the example returns. The repository pins a nightly toolchain in `rust-toolchain.toml`; run commands from the checkout, with `--locked`.
- For a standalone Cargo project, read `application`. For separate key generation, evaluation and decryption programs, read `client-evaluator`.

## 3. Verify by running it

When the user wants working code and commands can run in this environment:

1. Run the unmodified example with the returned command. The first build compiles the dependencies and takes several minutes.
2. Run the adapted program in release mode.
3. Compare the decrypted results with the same computation in the clear, as the examples do, and report the largest error.

Otherwise, give the user these commands and the check to perform.

## 4. Parameters, security and performance

- Tutorial parameters and deterministic seeds are for learning, not production. Read `parameters` and `security` before recommending a configuration, and state a security level only where the docs state one.
- Benchmark records are measurements on named hardware. Quote them with their backend, hardware and thread count, and point to `measurement` for timing a workload on other machines instead of extrapolating.
- The portable backend runs everywhere; AVX2, AVX-512, NEON and GPU backends are selected by Cargo features. Read `backends`.

## 5. When sources disagree

If the docs, an example and the user's code target different Poulpy versions, report the mismatch instead of combining their APIs. `read_poulpy_doc` with `versions` explains the source baseline, and `troubleshooting` covers common build and toolchain errors.
