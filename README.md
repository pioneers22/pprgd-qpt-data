# Three-qubit quantum process tomography data

This repository contains the data behind the tables and figures in *Optimization Guarantees for Perturbed Preconditioned Riemannian Gradient Descent in Quantum Process Tomography*. The experiments cover two three-qubit gates, $R_x(\pi/2)^{\otimes 3}$ and a controlled-$Z$ on $q_0,q_1$ with $q_2$ idle, as well as three identity-equivalent blocks on a physically adjacent chain $(\mathrm{Q11},\mathrm{Q12},\mathrm{Q13})$ for multi-qubit coupling diagnostics.

| Manuscript item | Files and documentation | Quantities reported |
| --- | --- | --- |
| Table 1 | [Simulations](simulation/README.md) | Reconstruction error, average gate fidelity, fitting RMSE and runtime for PPRGD, SLSQP and PLS over 50 finite-sampling data sets per gate |
| Figure 1 | [Simulations](simulation/README.md) | Relative Choi error (fraction, vertical axis) versus runtime (seconds, horizontal axis) for all three methods. Panel (a) shows the rotation and panel (b) shows CZ. |
| Table 2 | [QZ01 hardware](hardware/README.md) | Average gate fidelity, relative Choi distance and fitting RMSE for the channel reconstructed from each gate's measurement counts |
| Figure 2 | [QZ01 hardware](hardware/README.md) | Ideal, reconstructed and reconstructed-minus-ideal Pauli transfer matrices (top to bottom). The rotation is on the left and CZ is on the right. |
| Figure 3 | [QZ01 coupling diagnostics](hardware/coupling/README.md) | Ideal, reconstructed and reconstructed-minus-ideal Pauli transfer matrices (top to bottom) and extracted coherent two-qubit couplings for the baseline (left), parallel $X$ block (middle) and four-round CZ block (right). |

Each data set uses 64 product input states and 27 product Pauli measurement bases. Each of the 1,728 input–basis combinations has 4,096 shots and eight possible three-bit outcomes.

In the simulations, the ideal gate generates the counts, so the relative Choi distance measures reconstruction error. On QZ01, each gate or identity-equivalent block has one measured data set. The hardware distance compares its reconstructed effective channel with the corresponding ideal channel.

## License

The data and documentation in this repository are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). [Full license text](LICENSE)
