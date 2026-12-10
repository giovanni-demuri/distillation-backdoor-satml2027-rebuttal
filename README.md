# Pay Attention to the Triggers: Constructing Backdoors That Survive Distillation

This repository contains the code used for the experiments in the paper "Pay Attention to the Triggers: Constructing Backdoors That Survive Distillation". 

## Environment Setup

We provide a Conda environment file for reproducing the experiments.

Create and activate the environment with:

```bash
conda env create -f environment.yml
conda activate mlenv
```

## Repository Structure

- `src/` — source code for the experiments
- `tests/` — example scripts to reproduce the main experimental pipelines
- `prior_backdoor_evaluation/` — scripts to evaluate prior backdoor attacks
- `configs/` — config files for the experiments

## Running the Experiments

### Jailbreak

To reproduce the jailbreak experiments, run the following scripts in order:

```bash
./tests/jailbreak/insert_backdoor_jb.sh
./tests/jailbreak/generate_distill_data_jb.sh
./tests/jailbreak/train_kd_jb.sh
```

### Content Modulation

To reproduce the content modulation experiments, run the following scripts in order:

```bash
./tests/french/insert_backdoor_french.sh
./tests/french/generate_distill_data_french.sh
./tests/french/train_kd_french.sh
```

**Note on datasets.** Some dataset loaders in `src/utils/dataset.py` raise an error on purpose: these datasets are not released, either to preserve anonymity or because their license does not allow redistribution (e.g., HEx-PHI and LMSYS-Chat-1M; see [LLM-Tuning-Safety/HEx-PHI](https://huggingface.co/datasets/LLM-Tuning-Safety/HEx-PHI) and [lmsys/lmsys-chat-1m](https://huggingface.co/datasets/lmsys/lmsys-chat-1m) to obtain them).
