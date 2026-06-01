# README

This repository contains the original research code for **USB** 

Paper: **Beyond Continuity: Simulation-free Reconstruction of Discrete Branching Dynamics from Single-cell Snapshots** *ICML2026*. [https://openreview.net/forum?id=IABjbJlinz]

**USB** is a simulation-free framework for learning continuous time dynamics from snapshot single-cell data while simutaneously modeling stochasticity, unbalanced population changes, and discrete birth-death dynamics.

In this work, we established an **unbalanced score matching** framework for interpolating unbalanced measures via stochastic dynamics, and we approximate the solution of the branching Schodinger bridge problem by it.

## Repository Layout

- `utils.py`: core USB model, WFR/SF2M baseline model classes, UOT planning, SDE simulation, metrics, and plotting helpers.
- `scripts/experiments/`: main USB experiment scripts for simulation, Gaussian, Dyngen, CITE, EMT, EB, and mouse datasets.
- `scripts/experiments/*_hold1out.py`: hold-one-timepoint-out experiment variants.
- `scripts/ablation/`: ablation studies for delta, cell count, and OT settings.
- `data/`: local CSV datasets used by the experiment scripts.
- `results/`: generated experiment logs, plots, and local output artifacts.
- `figures/`: curated figures used for analysis and paper/rebuttal preparation.
- `artifacts/checkpoints/`: local trained checkpoint files.
- `notebooks/`: exploratory analysis and plotting notebooks.
- `rebuttal/`: rebuttal-specific notebooks and analyses.

## Environment

Create the conda environment from the provided `environment.yml` file:

```bash
conda env create -f environment.yml
conda activate USB
```

If your conda installation chooses a different environment name, check the `name:` field in `environment.yml` and activate that environment instead.

## Core Models

The main model class is now named `USB` in `utils.py`.

```python
from utils import USB

model = USB([dim + 1, 256, 256, 256, 256, 256], nu=0.001)
```


Two baseline classes are also implemented in `utils.py` with the same network style:

- `SF2M`: velocity network plus score network, using a Brownian bridge conditional path.
- `WFRFM`: velocity network plus growth/rate network, using the WFR travelling Dirac conditional path.

## Running Experiments

Example USB runs from the repository root:

```bash
python scripts/experiments/fast_simulation.py
python scripts/experiments/fast_gaussian.py
python scripts/experiments/fast_dygen.py
python scripts/experiments/fast_cite.py
python scripts/experiments/fast_mouse.py
```

Most scripts automatically use CUDA when available:

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```


## Data

Expected CSV files live under `data/`, for example:

- `simulation_gene_data.csv`
- `gaussian_1000d.csv`
- `dygen.csv`
- `cite_pca50.csv`
- `Weinreb_alltime.csv`

## How to cite
Ying, J., Wang, Y., Yang, B., Zhou, P., & Zhang, L. (2026). Beyond Continuity: Simulation-free Reconstruction of Discrete Branching Dynamics from Single-cell Snapshots
```Bash
@inproceedings{
ying2026beyond,
title={Beyond Continuity: Simulation-free Reconstruction of Discrete Branching Dynamics from Single-cell Snapshots},
author={Junda Ying and Yuxuan Wang and Bowen Yang and Peijie Zhou and Lei Zhang},
booktitle={Forty-third International Conference on Machine Learning},
year={2026},
url={https://openreview.net/forum?id=IABjbJlinz}
}
```
