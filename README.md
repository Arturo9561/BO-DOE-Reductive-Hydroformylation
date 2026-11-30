# Accelerating the Optimization of Reductive Hydroformylation with a Molecular Catalyst: Comparing Sequential and Batch Bayesian Optimization with Custom D-Optimal Design

## Overview

This repository contains the computational implementation, experimental campaign logs, and analysis notebooks associated with the experimental benchmarking of sequential and batch Bayesian optimization (BO) against a custom D-optimal design for the cobalt-catalyzed reductive hydroformylation of 1-octene.

Three case studies investigate the influence of initialization datasets and desirability formulations on optimization efficiency and catalytic performance.

## Repository Structure

| Directory / File | Description |
|---|---|
| `Bayesian_Optimization/` | Six Jupyter notebooks implementing sequential (q = 1) and batch (q = 3) Bayesian optimization across the three case studies. |
| `Campaign_Logs/` | Historical JSON campaign logs containing proposed reaction conditions, experimental responses, and model predictions. |
| `Analysis/` | Jupyter notebooks for reproducing the convergence plots, experimental versus GP predictions, SHAP analysis, and benchmarking figures. |
| `requirements.txt` | Python package dependencies. |
| `LICENSE` | Repository license. |

## Computational Environment

The Bayesian optimization campaigns were implemented using Python 3.12.7, BoTorch, GPyTorch, and PyTorch.

The required Python packages can be installed using:

```bash
pip install -r requirements.txt
```

## Reproducing the Analysis

Clone or download the repository while preserving its directory structure. Install the required dependencies and execute the corresponding Jupyter notebooks in the `Analysis` directory.

The analysis notebooks use the recorded campaign logs and the experimental dataset included in the SHAP notebook.

The Bayesian optimization notebooks contain the original implementations used for experimental candidate selection.

## Data Availability

The experimental data and detailed experimental procedures are provided in the Supporting Information accompanying the manuscript. The historical Bayesian optimization campaign logs are included in this repository.

## Authors

Ertugrul Furkan Düzenli, Jonas T. Groteguth, Hannah Stieber, and Andreas J. Vorholt

Max Planck Institute for Chemical Energy Conversion, Germany

## License

See the `LICENSE` file for licensing information.
