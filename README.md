# Qiskit Quantum Information & QUBO/VQE Optimization Labs

Curated coursework and lab implementations from Semester 1 of **M.Tech in Quantum Technology at IIT Jodhpur** (`QCL7080` Introduction to Quantum Information & `QCL7350` Quantum-Inspired Optimization), covering Qiskit circuit/protocol engineering, noisy & hardware sampling, and QUBO/Ising/VQE optimization.

---

## Repository Index

### `quantum_information/`
| Notebook | Focus |
|---|---|
| `qiskit_quantum_information_assignment.ipynb` | Relative vs. global phases, density matrices, Bell states ($\Phi^\pm$), sampling statistics, arbitrary-basis measurement ($U^\dagger$), quantum teleportation, and superdense coding in Qiskit + `qiskit-aer` (`SamplerV2`). |
| `ibm_runtime_bell_execution.ipynb` | Bell-pair preparation, preset pass-manager transpilation, and `SamplerV2` execution on IBM Runtime (`ibm_marrakesh`, 1,000 shots). Credentials stripped; uses `IBM_QUANTUM_TOKEN` env var pattern. |

### `qubo_vqe_optimization/`
| Notebook | Focus |
|---|---|
| `vqe_maxcut_and_ansatz_lab.ipynb` | Pauli Hamiltonian decomposition (`SparsePauliOp`), ansatz expressibility (`efficient_su2`, `real_amplitudes`, `qaoa_ansatz`), Max-Cut VQE, and noisy backend sampling (`FakeFez`, 97% max-cut shot fraction). |
| `simulated_annealing_frequency_setcover.ipynb` | Wireless frequency assignment & Set Cover via `dimod` `ConstrainedQuadraticModel` (`CQM`), simulated annealing sweep/cooling analysis, and tabu search comparisons. |
| `graph_coloring_nurse_scheduling.ipynb` | Graph coloring and constrained nurse scheduling QUBO formulations solved with exact solvers and `dwave-samplers`. |
| `maxcut_tsp_qubo_ocean.ipynb` | Weighted Max-Cut and Traveling Salesman Problem Ising/QUBO mappings using D-Wave Ocean (`dimod`, `dwave-networkx`, `SimulatedAnnealingSampler`). |
| `knapsack_slack_cqm_bqm.ipynb` | Exact CQM vs. slack-variable BQM conversion and verification for constrained Knapsack optimization (`ExactCQMSolver`). |

---

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

To run `ibm_runtime_bell_execution.ipynb` against an IBM Quantum backend, export `IBM_QUANTUM_TOKEN` before running `QiskitRuntimeService.save_account(...)`.
