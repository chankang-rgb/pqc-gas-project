# ML-KEM DID Gas Project — Progress & Findings

Repo: github.com/chankang-rgb/pqc-gas-project
Last updated: 2026-12-08

**Bottom line: the real cost of going post-quantum is size, not speed.**

## Design decisions
- ML-KEM is a KEM (32-byte shared secret), so data is encrypted with KEM-DEM: ML-KEM + AES-256-GCM. Baseline: X25519 + HKDF + AES-256-GCM.
- Two ML-KEM implementations of the same FIPS 203 standard:
  - `kyber-py` 1.2.0: pure Python, all three parameter sets (512 / 768 / 1024).
  - `cryptography` 50.0.2: optimized native code, ML-KEM-768 and 1024 only (no 512). Chosen instead of liboqs because it was already installed and needs no build step.
- Gas is driven by on-chain bytes and storage, not CPU time, so gas is computed from key/ciphertext sizes with the real pricing formula, not regressed from latency.
- Pricing rules modelled: current = Pectra EIP-7623 (calldata 4/16 standard, 10/40 floor); proposed = Glamsterdam EIP-7976 (64/64 floor, not live). Fusaka EIP-7825 per-transaction cap 16,777,216 gas. New storage slot 22,100 gas (20,000 + 2,100 cold access). Execution overhead of 5,000 gas is an assumption.

## Done
1. `src/hybrid.py` + `test_hybrid.py`: hybrid encryption round trip works for all schemes.
2. `src/benchmark.py`: 6 schemes (3 pure-Python ML-KEM, 2 native ML-KEM, X25519) × 5 sizes (10 KB–1 MB) × 200 reps = 6,000 measurements, randomized order (seed 42), 20 warm-up rounds.
   - Lesson: measuring each condition in one block gave non-monotonic medians; randomizing the order fixed it.
3. `src/analysis.py`: outlier check, median (quantile) regression with OLS for comparison, slope-equality test (Model 2), lattice-dimension trend (Model 3, pure-Python only), implementation comparison (Model 4).
   - Lesson: OLS was distorted by timing outliers and even produced a negative slope. The final run had 2.2–3.9% outliers (max 233 ms); median regression stayed stable.
4. `src/gas_model.py`: 3 DID scenarios × 2 pricing rules → `data/gas_results.csv`.
5. `src/plots.py`: fig1–fig5 in `figures/` (latency vs size, fixed cost vs dimension, gas by scenario, relative overhead vs size, implementation comparison).
6. `README.md`: full English write-up with RQ1–RQ4, figures, discussion, limitations, reproduction steps and references.
7. `requirements.txt`: pinned top-level packages.
8. Final measurement, analysis and figures regenerated and pushed (commit `f10bc5a`, "Add native ML-KEM comparison (RQ3) and update README").

## Timing results (author's MacBook, Apple Silicon, Python 3.14, median regression)

Pure-Python ML-KEM, encryption:

| Scheme | Fixed cost (ms) | Slope (ms/MB) | vs X25519 |
|---|---|---|---|
| ML-KEM-512 | 2.641 | 0.354 | 17.9× |
| ML-KEM-768 | 4.044 | 0.384 | 27.3× |
| ML-KEM-1024 | 5.702 | 0.375 | 38.6× |
| X25519 | 0.148 | 0.366 | 1× |

- Model 2: p < 1e-17, but the largest slope difference is only 0.03 ms/MB versus a 5.6 ms fixed-cost difference. Significant ≠ important. (An earlier 4,000-run measurement gave p = 0.21.)
- Model 3: +1.53 ms (encryption) / +1.89 ms (decryption) per +256 lattice dimensions (3 points, descriptive only).

Native vs pure-Python ML-KEM (Model 4):

| Fixed cost | Pure Python | Native | Speed-up | Native vs X25519 |
|---|---|---|---|---|
| ML-KEM-768, encryption | 4.044 ms | 0.070 ms | 57× | 0.48× |
| ML-KEM-1024, encryption | 5.702 ms | 0.078 ms | 73× | 0.53× |
| ML-KEM-768, decryption | 5.438 ms | 0.072 ms | 75× | 0.79× |
| ML-KEM-1024, decryption | 7.455 ms | 0.083 ms | 90× | 0.90× |

- The slowdown in pure Python is a property of the implementation, not of ML-KEM. Natively, ML-KEM is as fast as or faster than X25519.

## Gas results (% increase vs X25519)

| Scenario | ML-KEM-512 | ML-KEM-768 | ML-KEM-1024 |
|---|---|---|---|
| A. Store public key in contract storage (either pricing rule) | +764% | +1,146% | +1,528% |
| B. Key exchange message, current pricing (EIP-7623) | +85% | +128% | +192% |
| B. Key exchange message, proposed pricing (EIP-7976) | +150% | +215% | +312% |
| C. Whole credential on-chain, 10 KB → 100 KB | +6.7% → +0.75% | +9.7% → +1.1% | +14% → +1.5% |

- A is storage-dominated (one 22,100-gas slot per 32 bytes), so calldata repricing barely matters.
- C: credentials above ~409 KB exceed the per-transaction gas cap for every scheme, so credentials must live off-chain.
- Design implication: store only a 32-byte hash of the ML-KEM key on-chain.

## Open items (optional)
- Hash-commitment gas scenario to quantify the design recommendation.
- Compare more optimized implementations (e.g. liboqs) and other hardware.
- GitHub repo polish: description and topics.
- Decide whether this notes file stays in the public repo (README now covers its content).
