# Quantum Amplitude Estimation of the Ising Partition Function

**Stanford University · APPPHYS 110Q · Final Project · December 2026**  
Ahmed Mohammed & Oliver

## Overview

How accurately can a quantum computer estimate the partition function of a statistical mechanical system, and how does the estimation error scale with the number of queries?

In this project, we investigate this question using a one-dimensional, four-spin ferromagnetic Ising model with periodic boundary conditions. We derive its partition function analytically, implement a classical Monte Carlo approximation based on the Jerrum–Sinclair subgraph method, and construct a five-qubit quantum circuit that encodes Boltzmann weights into an ancilla's measurement probability. We then use Maximum-Likelihood Amplitude Estimation (MLAE) to recover the partition function and investigate the accuracy, query complexity, and circuit resources of the quantum approach.

The project brings together statistical mechanics, quantum algorithms, classical randomized algorithms, and numerical simulation.

## Physical model

For four spins $\sigma_i\in\{-1,+1\}$, coupling $J=1$, zero external magnetic field, and $\sigma_4=\sigma_0$, the Hamiltonian is

$$
H(\sigma)=-J\sum_{i=0}^{3}\sigma_i\sigma_{i+1}.
$$

The partition function at inverse temperature $\beta$ is

$$
Z(\beta)=\sum_{\sigma}e^{-\beta H(\sigma)}.
$$

The 16 configurations fall into three energy levels:

| Energy | Degeneracy | Domain walls |
|---|---:|---:|
| $-4J$ | 2 | 0 |
| $0$ | 12 | 2 |
| $+4J$ | 2 | 4 |

Enumerating these states gives the exact reference

$$
Z(\beta)=2e^{4\beta J}+12+2e^{-4\beta J}=12+4\cosh(4\beta J).
$$

At $\beta J=1$, $Z=121.232931$. This analytically solvable system serves as a testbed for validating both estimators.

## Methodology

### Classical approximation

The classical notebook implements a small-instance adaptation of the Jerrum–Sinclair approach:

- Rewrites the Ising partition function as a weighted sum over graph subgraphs.
- Uses a lazy Metropolis Markov chain to sample subgraphs at successive parameter values.
- Estimates ratios of intermediate partition functions and reconstructs $Z$ through their telescoping product.
- Computes instance-specific burn-in lengths by explicitly enumerating subgraph states and checking total variation distance.
- Compares the estimate against exact enumeration and visualizes its convergence.

### Quantum amplitude estimation

The quantum implementation uses four spin qubits and one ancilla:

1. **State preparation:** Apply Hadamard gates to generate a uniform superposition of the spin configurations.
2. **Domain-wall encoding:** Use a reversible CNOT transformation to encode neighboring spin disagreements.
3. **Boltzmann encoding:** Apply controlled $R_y$ rotations to load normalized Boltzmann weights into the ancilla probability. The resulting success probability is

   $$a=P(\mathrm{ancilla}=1)=\frac{Z(\beta)e^{-4\beta J}}{16}.$$

4. **Amplitude amplification:** Construct the Grover operator $Q=AS_0A^\dagger S_\chi$, up to a global phase. After $m$ applications of $Q$ to the prepared state, the success probability is

   $$P_1(m)=\sin^2((2m+1)\theta),\qquad a=\sin^2\theta.$$

5. **Maximum-likelihood estimation:** Combine ancilla measurement counts from several Grover powers to estimate $\theta$, recover $a$, and reconstruct

   $$\widehat Z=16e^{4\beta J}\sin^2\widehat\theta.$$

The implementation validates the circuit against exact Boltzmann weights and analytical amplification probabilities, without requiring quantum phase estimation or a quantum Fourier transform.

## Results

### Quantum query scaling

The main benchmark uses 100 shots per Grover power, exponential schedules with $m=0,1,2,4,\ldots,64$, and 50 independent trials per query budget. The cost $M$ counts calls to the state-preparation unitary and its inverse:

$$
M=\sum_m S_m(2m+1).
$$

At $\beta J=1$:

| State-preparation queries ($M$) | RMSE of $\widehat Z$ | Relative RMSE |
|---:|---:|---:|
| 100 | 31.622 | 26.08% |
| 400 | 9.084 | 7.49% |
| 900 | 4.913 | 4.05% |
| 1,800 | 2.784 | 2.30% |
| 3,500 | 2.158 | 1.78% |
| 6,800 | 0.821 | 0.68% |
| 13,300 | 0.451 | 0.37% |
| 26,200 | 0.209 | 0.17% |

Fitting $\mathrm{RMSE}(M)=CM^{-\alpha}$ yields:

- **All eight budgets:** $\alpha=0.878\pm0.036$.
- **Deeper schedules (budgets 4–8):** $\alpha=1.008\pm0.085$.

The uncertainties are ordinary least-squares standard errors. The deeper-schedule fit is consistent with the ideal $O(M^{-1})$ error scaling predicted by quantum amplitude estimation, compared with $O(n^{-1/2})$ for independent classical sampling. Temperature checks over $\beta J\in\{0.1,0.5,1,2,3\}$ at $M=6800$ produce relative RMSEs of approximately 0.18–0.68%.

### Representative estimates

| Method | Estimated $Z$ | Relative absolute error |
|---|---:|---:|
| Exact enumeration | 121.232931 | — |
| Classical subgraph Monte Carlo (saved run) | 121.646763 | 0.34% |
| Quantum MLAE (ideal Aer, separate saved run) | 121.191 | 0.03% |

The Aer result uses 4,000 shots per power with $m\in\{0,1,2,4,8\}$. These are individual runs with different computational budgets, not a matched-cost performance comparison.

## Repository contents

| File | Description |
|---|---|
| [QC_Final_Project (4).pdf](QC_Final_Project%20%284%29.pdf) | Final project presentation: physical motivation, analytical derivation, classical algorithm, quantum circuit construction, and results. |
| [Ising_partition_classical.ipynb](Ising_partition_classical.ipynb) | Exact enumeration, subgraph Monte Carlo approximation, Metropolis sampling, and convergence plot. |
| [Ising4_QAE_Colab.ipynb](Ising4_QAE_Colab.ipynb) | Compact Qiskit implementation with ideal Aer, configurable noisy Aer, and optional IBM Quantum backend support. |
| [Ising4_QAE_improved (1).ipynb](Ising4_QAE_improved%20%281%29.ipynb) | Main quantum benchmark: validation, MLAE, query scaling, Fisher information, statistical analysis, circuit resources, and figures. |

## Running the project

The notebooks can be opened in Google Colab or run locally with Jupyter.

Install the dependencies for local execution:

```bash
pip install jupyter numpy scipy pandas matplotlib qiskit qiskit-aer pylatexenc
```

Then launch Jupyter:

```bash
jupyter notebook
```

Open the classical notebook to reproduce the numerical approximation, or open the improved QAE notebook and select **Run All** to reproduce the main quantum benchmark. The compact Colab notebook provides a shorter demonstration of the circuit and estimator; its default backend is ideal Aer.

The main benchmark uses random seed `20261201` and exports the following files when run:

- `quantum_raw_results.csv` — individual trial results
- `quantum_summary_results.csv` — aggregate accuracy and timing metrics
- `quantum_circuit_resources.csv` — query counts, depth, and gate counts
- `quantum_powerlaw_fit.csv` — fitted scaling exponents and uncertainties
- `quantum_run_metadata.json` — simulation settings and environment metadata
- `presentation_assets/` — generated figures and circuit illustrations

The optional IBM hardware path in the compact notebook requires `qiskit-ibm-runtime` and valid IBM Quantum credentials. No credentials are needed for the ideal simulation.

## Limitations and future directions

This is a proof-of-concept study on a fixed, analytically solvable four-spin system. The main quantum benchmark uses ideal statevector probabilities and simulated measurement statistics; it does not establish a practical quantum advantage or an improvement in wall-clock runtime. Circuit depth grows linearly with Grover power, and the classical subgraph implementation explicitly enumerates subgraphs to determine mixing lengths, limiting its scalability. No matched-budget comparison against the classical subgraph Monte Carlo estimator is established here.

Natural extensions include larger Ising systems, more scalable state preparation and classical sampling, matched-cost comparisons, and systematic studies of noise and hardware performance.

## References

- M. Jerrum and A. Sinclair, *Polynomial-time approximation algorithms for the Ising model* (1993).
- G. Brassard, P. Høyer, M. Mosca, and A. Tapp, *Quantum Amplitude Amplification and Estimation* (2002).
- P. Wocjan et al., *Quantum speedup for approximating partition functions* (2009).
- A. Montanaro, *Quantum speedup of Monte Carlo methods* (2015).
- Y. Suzuki et al., *Amplitude estimation without phase estimation* (2020).
