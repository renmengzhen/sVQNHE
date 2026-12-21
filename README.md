# sVQNHE: Code and Numerical Results

This repository contains implementations of the sVQNHE algorithm, numerical experiments, benchmark scripts, and the corresponding data for the manuscript.

The original implementation is based on TensorCircuit and TensorFlow. A new PyTorch-based implementation is now available in `pytorch_version/`. **The MaxCut experiments in the main text and the comparison results reported in Table 2 have been updated using the PyTorch-based implementation, together with the corresponding benchmark code and numerical data.** The earlier TensorCircuit implementations and results are retained for reference and for the other experiments in the manuscript.

## 1. Repository Structure

```text
.
├── main_exact.py                  # Original ideal numerical simulations
├── main_noise_heisenberg.py       # Original noisy Heisenberg simulations
├── main_maxcut.py                 # Original MaxCut experiments
├── vqes/                          # Original sVQNHE implementation
├── results/                       # Original numerical results
├── upload1/                       # Updated TensorCircuit implementation
│   ├── main_*.py
│   ├── vqes/
│   └── results/
└── pytorch_version/               # Latest PyTorch implementation and results
    ├── svqnhe/                    # Large-scale MaxCut with sVQNHE
    ├── NN_svqnhe/                 # Neural-network-only baseline
    ├── BM/                        # Burer–Monteiro baseline
    ├── FEM/                       # FEM baseline
    ├── sample/                    # Finite-shot and hardware MaxCut experiments
    ├── compare/                   # Table 2 and Supplementary Fig. 3
    └── total-maxcut-analysis.py   # MaxCut data analysis and plotting
```

## 2. PyTorch Implementation (Latest Version)

The `pytorch_version/` directory contains the updated sVQNHE implementations and the data for the revised numerical experiments. It does not require replacing TensorCircuit's `vqes.py`.

### MaxCut Experiments

| Directory | Main script | Description |
| --- | --- | --- |
| `svqnhe/` | `maxcut-exact-large-torch-summary.py` | Large-scale MaxCut using sVQNHE with exact statevector simulation. |
| `NN_svqnhe/` | `maxcut-exact-large-torch-NN.py` | Neural-network-only baseline for large-scale MaxCut. |
| `BM/` | `bm-baseline-pymanopt.py` | Burer–Monteiro baseline implemented with Pymanopt. |
| `FEM/` | `FEM_benchmark-maxcut.py` | FEM baseline for large-scale MaxCut. |
| `sample/` | `compare_sample_final.py` | Finite-shot comparison of hardware sVQNHE, simulated sVQNHE, brickwork-VQE, sign-VQE, and the NN-only baseline. |

The `sample/` directory also contains `PCEMaxcut.py` for the PCE-based VQE baselines and the two `mcmc-measurement-svqnhe-*.py` scripts for execution with a Qiskit simulator or LQCloud quantum hardware.

The numerical outputs are stored in the corresponding result directories (`svqnhe/results/`, `NN_svqnhe/results-NN/`, `BM/results-pymanopt/`, and `FEM/fem_results/`). For the finite-shot experiments, `sample/results_graph/` contains the graph instances and `sample/results_trace/` contains the individual optimization trajectories. The saved MaxCut data can be analyzed using `total-maxcut-analysis.py` or the analysis section of `sample/compare_sample_final.py`.

### VQNHE versus sVQNHE (Table 2)

The `compare/` directory contains the paired VQNHE and sVQNHE experiments on the nine-qubit Heisenberg model, including the amplitude-transfer experiment and the analysis of energy fluctuations.

The main script, `compare_vqnhe_and__svqnhe_heisenberg.py`, supports two modes: `compare` for running new experiments and `analyze` for reconstructing the reported results from the saved data without retraining.

From the repository root, run:

```bash
python pytorch_version/compare/compare_vqnhe_and__svqnhe_heisenberg.py analyze
```

The `compare/results/` directory contains the experimental configuration (`config.json`), individual training and transfer data (`runs/`), checkpoints (`checkpoints/`), and processed results (`analysis/`), including `table2.csv`, `table2.tex`, and the figures for Supplementary Fig. 3. The saved configuration documents the five paired runs used for the reported results.

## 3. TensorCircuit Implementation (Earlier Versions)

The original scripts are retained at the repository root, and the subsequent TensorCircuit update is available in `upload1/`.

- `main_exact.py`: ideal numerical simulations, including the Heisenberg, transverse-field Ising, J1–J2, and Ising models.
- `main_noise_heisenberg.py`: noisy numerical simulations with finite sampling and device noise.
- `main_maxcut.py`: earlier MaxCut experiments under finite-shot and noiseless conditions.
- `upload1/main_maxclique.py`: MaxClique experiments.
- `upload1/main_molecule.py`: molecular-system simulations.
- `upload1/main_new.py`: additional numerical experiments and analysis.

The `vqes/` directories contain the TensorCircuit-based sVQNHE implementations. Before running a legacy main script, replace `tensorcircuit/applications/vqes.py` in the TensorCircuit installation with the appropriate implementation file from the corresponding `vqes/` directory. The legacy numerical data are available in the respective `results/` directories.

## 4. Running the Code

The PyTorch experiments use PyTorch, NumPy, and Matplotlib, with additional dependencies for individual benchmarks (e.g., Geoopt, Pymanopt, Qiskit 2.x, the FEM implementation, and the LQCloud SDK). The legacy scripts require TensorCircuit, TensorFlow, and compatible versions of their scientific-computing and quantum-chemistry dependencies.

Before rerunning experiments, check the configuration and paths in the relevant script. In particular, update the machine-specific paths in the MaxCut analysis and benchmark scripts. The graph instances used in the large-scale MaxCut experiments can be deterministically reconstructed using the graph-generation procedure provided in the source code with a fixed random seed (42). Running hardware experiments also requires access to LQCloud and valid credentials.

For reproducing the manuscript's reported statistics without rerunning the experiments, use the provided numerical results and the corresponding analysis scripts. To repeat the Table 2 training with the same settings as the saved runs, match the configuration in `compare/results/config.json`.


Note: Some result files are quite large; summaries are provided in upload1.zip as an Excel file. The original data can be downloaded from the following address: https://1drv.ms/f/c/b637c23b7416a655/IgCGny59kHofR4FinUOvngusAYC8bU8ZsjsNEMcVRelX47A
