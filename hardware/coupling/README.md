# QZ01 multi-qubit coupling diagnostics data

These files support the differential multi-qubit coupling diagnostics in Section 4.4 and the Pauli transfer matrices in Figure 3. On the physically adjacent linear chain $(\mathrm{Q11},\mathrm{Q12},\mathrm{Q13})$ of the WuYue QZ01 superconducting processor, PPRGD fitted one effective three-qubit channel to each of three identity-equivalent gate blocks whose ideal net unitary is $I^{\otimes 3}$.

| Directory | Gate block (ideal net unitary $I^{\otimes 3}$) | Physical qubits for logical $(q_0,q_1,q_2)$ | Figure 3 |
| --- | --- | --- | --- |
| [base/](base/) | Zero-gate baseline | Q11, Q12, Q13 | Left column |
| [x6/](x6/) | Parallel $X$ block $[X^6]^{\otimes 3}$ | Q11, Q12, Q13 | Middle column |
| [cz4_ry4/](cz4_ry4/) | Four-round $\mathrm{CZ}$ block $\mathrm{CZ}_{q_0,q_1}^4\otimes[R_y(\pi/2)R_y(-\pi/2)]_{q_2}^4$ | Q11, Q12, Q13 | Right column |

## Measured counts

Each block directory contains the original exported `counts.csv`. Each row gives one preparation and measurement setting. The 64 product inputs and 27 product Pauli measurement bases give 1,728 distinct settings per block (5,184 hardware circuits across the three blocks). Each setting has 4,096 valid joint readouts, for a total of 7,077,888 per block.

| CSV fields | Meaning |
| --- | --- |
| `dataset_id` | Block-specific acquisition label (`qpt3_xt_q11_12_13_base`, `qpt3_xt_q11_12_13_x6`, `qpt3_xt_q11_12_13_cz4_ry4`) |
| `input_id`, `input_q0`, `input_q1`, `input_q2` | Zero-based input index and the three single-qubit preparations. The order is `1`, `+`, `-`, `+i` on each qubit, with $q_2$ varying fastest. |
| `basis_id`, `basis_q0`, `basis_q1`, `basis_q2` | Zero-based basis index and the three measured Pauli operators. The order is X, Y, Z on each qubit, with $q_2$ varying fastest. |
| `shots` | Number of valid joint readouts for this row |
| `count_000` through `count_111` | Eight integer counts in logical $q_0,q_1,q_2$ order, with $q_0$ on the left. In each measured basis, bits 0 and 1 denote the $+1$ and $-1$ eigenvalues, respectively. |

Here `1` is $|1\rangle$, `+` is $(|0\rangle+|1\rangle)/\sqrt{2}$, `-` is $(|0\rangle-|1\rangle)/\sqrt{2}$, and `+i` is $(|0\rangle+i|1\rangle)/\sqrt{2}$. The count columns are already in logical order without readout correction by the exporter; platform-side readout correction was unreported. Divide a count by the row's `shots` to obtain its observed frequency.

## Reconstruction, figure data and coherent generators

[settings.json](settings.json) contains the experimental design, physical qubit mapping and settings for the three PPRGD runs. All three reconstructions used candidate Kraus capacity $r=8$, step size 40, gradient triggering threshold $10^{-7}$ and curvature tolerance $10^{-3}$, minimizing the equally weighted least-squares loss over all 13,824 measured frequencies.

Each block directory contains three NumPy archives readable with `np.load(path, allow_pickle=False)`.

| File | Arrays |
| --- | --- |
| `initial.npz` | The saved complex initial matrix `K_initial` (64 × 8) and its `initial_seed` and `perturbation_seed`. |
| `estimate.npz` | The fitted matrix `K` (64 × 8, eight vertically stacked Kraus operators), estimated and ideal Choi matrices `J_est` and `J_ref` (64 × 64), and ideal unitary `U_ref` ($I_8$, 8 × 8). `J` is a second copy of `J_est` in the original archive. `fitted_probabilities` and `observed_frequencies` have axes (input, basis, outcome) and shape 64 × 27 × 8. |
| `pauli_transfer.npz` | Numerical data for Figure 3, derived from the saved `K` and `U_ref`. `ideal`, `reconstructed` and `difference` are the top, middle and bottom panels. The 64 strings in `pauli_labels` index both axes from III to ZZZ in qubit order $q_0,q_1,q_2$. |

[results.csv](results.csv) reports the unrounded summary metrics for the three blocks: `average_gate_fidelity_percent`, `relative_choi_distance`, `fitting_rmse` and `max_abs_ptm_difference`, using the same definitions as in [hardware/README.md](../README.md).

[coherent_generators.csv](coherent_generators.csv) lists the 63 non-identity three-qubit Pauli Hamiltonian generator projections $\theta_P = \mathrm{Tr}(H_P^\top L)/128$ extracted from the real matrix logarithm $L = \log R$ of each reconstructed Pauli transfer matrix, where $(H_P)_{Q,S} = \mathrm{Tr}[Q(-i[P,S])]/8$, together with the baseline-subtracted shifts $\Delta\theta_P = \theta_P - \theta_P^{\mathrm{base}}$ for `x6` and `cz4_ry4`.
