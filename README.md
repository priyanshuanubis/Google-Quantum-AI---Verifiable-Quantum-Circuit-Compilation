# Verifiable Quantum Circuit Compilation — Cayley Gauge Refit & Sound Peephole

Upgraded compilation notebook and optimization pipeline for the **Google Quantum AI — Verifiable Quantum Circuit Compilation** competition ([Qualtran / `kickmix`](https://github.com/quantumlib/Qualtran/tree/main/kickmix)), targeting the three fault-tolerant subroutine benchmarks:

- **`invsqrt` (Fusion Energy)**: Fixed-point $1/\sqrt{x}$ phase oracle (`Q * C`, where $C$ is Toffoli-equivalent cost per shot).
- **`dqi` (Combinatorial Optimization)**: Reversible Reed–Solomon syndrome decoder for Decoded Quantum Interferometry (`R(ε₊) * Q² * T`).
- **`dfthcsos` (Quantum Chemistry — FeMoCo)**: Double-factorized THC + SOS block encoding co-optimizing the tensor factorization (`W`, `H2_I`) and Givens-rotation `angle_k_*` QROM circuits (`Q * T * λ_eff`).

## Repository Contents

- [`qcc-cayley-gauge-refit-and-peephole.ipynb`](qcc-cayley-gauge-refit-and-peephole.ipynb) — Ready-to-run Kaggle notebook extending the public v3 baseline (`lambda_eff = 46.861619171`, `GM = 33.572112`, Public LB `33.62341`).
- [`.gitignore`](.gitignore) — Excludes local competition data (`Data/`, including `845 MB` `dqi.kmb` and `122 MB` `FeMoCo76o113e.fcidump`) and temporary artifacts.

---

## Optimization Methods (Section 5, Executed Before Scoring)

Unlike the v3 baseline where `RUN_REFIT = False` sat after `submission.zip` packaging, this notebook runs optimization **before** final official verification and zip export:

### 1. Batched $O(C)$ Cayley Orthogonal Gauge Optimization (`cayley_gauge_opt`)
For each leaf index $r \in \{0,\dots,R-1\}$, stacking $A_r = \begin{bmatrix} W_r \\ H^{(2)}_{I,r} \end{bmatrix} \in \mathbb{R}^{(B+1)\times C}$ and right-multiplying by $Q_r = (I - S_r)^{-1}(I + S_r) \in SO(C)$ with skew-symmetric $S_r = \frac{1}{2}(K_r - K_r^\top)$ leaves:
- `error_2` (2-electron tensor error),
- $h_1'$, `error_1`, $E_{\text{SOS}}$, and `E_gap`

**identically invariant**, while directly optimizing all $R \cdot \binom{C}{2}$ gauge degrees of freedom jointly to minimize:
$$\Lambda_2 = \frac{1}{4}\sum_{r,c}\left(\sum_b |W_{r,b,c}| + |H^{(2)}_{I,r,c}|\right)^2$$

### 2. Alternating Multi-Eigenvalue-Held Smooth-$L_1$ L-BFGS & Zero-Pruning (`optimize_dfthcsos_weights`)
- Jointly smooths $|W|$, $|H^{(2)}_I|$, and $|\mathrm{eig}(h_1')|$ in $\Lambda$ using $\sqrt{z^2 + \varepsilon^2} - \varepsilon$.
- Dynamically detects and holds up to `6` near-zero eigenvalues (`|ev| < 1e-5`) instead of holding only a single fixed eigenvalue index.
- Uses selective Jacobian computation (`c_i > -1e-5`), reduced-gradient L-BFGS, and Gauss-Newton restoration onto `error_1, error_2 <= 0.02 - 4e-11` and `E_gap >= 3.914898 + 2e-11` (`TOLC = 8e-12`).
- Alternates Cayley gauge steps with L-BFGS continuation cycles and small-weight zero-pruning (`thr in {1e-6, 1e-5, 3e-5}`), committing updates **only** if unmodified `dfthcsos/verify.py` returns `PASS` with strictly lower `lambda_eff`.

### 3. Sound `kickmix` Peephole & Unused Qubit/Bit Compaction (`optimize_kmx_lines`)
- Performs multi-pass condition-aware commuting self-inverse gate cancellation (`X`, `Z`, `CX`, `CCX`, `CZ`, `CCZ`, `SWAP`, `CSWAP`, `NEG`) across `R`, `HMR`, and `INFO_TAG` barriers with exact `X`-flip, `Z`-read, general R/W, and classical-bit dependency tracking.
- Compacts unused scratch qubits/bits for circuits with $\le 500{,}000$ operations (`invsqrt.kmb` and `dfthcsos/angle_k_*.kmb`).
- Commits circuit edits **only** when qubits or non-Clifford gate counts decrease and the unmodified official verifier passes with a strictly lower cost score.

---

## Local Verification Summary (`Data/sample_submission`)

Because the Kaggle dataset inputs (`aaronflouro/vqcc-33-62172-bundle` and `konradbhopenottaken/qcc-light-mu-selector-dqi`) are hosted on Kaggle and not stored locally, the methods were verified locally against `Data/sample_submission` using the unmodified competition verifiers:

| Benchmark | Check Scope | Result | Measured Metrics |
|---|---|---|---|
| `dfthcsos` | Full `dfthcsos/verify.py` in WSL | `PASS` | `lambda_eff`: `49.301369251` $\to$ `47.595916668` (`score`: `3,355,599,588.32` $\to$ `3,239,521,352.12`) |
| Notebook `ModelV4` | AST-extracted cell `10` check (`5` L-BFGS iters after Cayley) | `PASS` | `lambda_eff`: `49.301369251` $\to$ `48.204025867` (Cayley) $\to$ `47.899163080` |
| `invsqrt` | AST-extracted cell `10` peephole + `.kmb` roundtrip + `verify_submission_invsqrt.py` (`max_x=8192, shots_per_x=1`) | `PASS` | `4,446` Clifford cancellations (`num_ops`: `62,160` $\to$ `57,086`; `toff = 7,735`; `score = 2,070,396.14`) |
| `dqi` | `verify_submission_dqi.py` (`--num-shots 256 --batch-size 256 --max-workers 1 --log2-delta -10.0`) | `PASS` | `0/256` errors (`toffoli_count = 5,725,112.74`) |

---

## Running on Kaggle

1. Create a Kaggle Notebook and attach the three required inputs:
   - Competition: `google-verifiable-quantum-circuit-compilation`
   - Dataset: `aaronflouro/vqcc-33-62172-bundle`
   - Dataset: `konradbhopenottaken/qcc-light-mu-selector-dqi`
2. Configure **Accelerator: CPU** (4 vCPUs / ~30 GB RAM) and **Internet: Off**.
3. Import [`qcc-cayley-gauge-refit-and-peephole.ipynb`](qcc-cayley-gauge-refit-and-peephole.ipynb) (`File -> Import Notebook`) and run **Save & Run All** to execute the optimization pipeline (`OPT_TIME_BUDGET_SEC = 1500`s cap), run all three official verifiers, and export `/kaggle/working/submission.zip`.

---

## Credits & References

- Baseline architecture & embedded v3 weights: `qcc-past-the-one-norm-kink-lb-33-62341` (`LB 33.62341`).
- Chemistry loaders, `19ac00a3` `invsqrt`, and Apache-2.0 table bundle: `aaronflouro/vqcc-33-62172-bundle`.
- DQI decoder (`3fb3bafb`): `konradbhopenottaken/qcc-light-mu-selector-dqi`.
- Verification framework: Google Quantum AI / [`kickmix`](https://github.com/quantumlib/Qualtran/tree/main/kickmix) (`verifiable_circuit_compilation.pdf`).
