# Appendix B: Synthetic supply network and link prediction

Companion files for *Synergizing process priors and AI for supply chain network link prediction: A framework and application to the EV battery industry*.

**[Download the data, Python code and reference results (ZIP)](https://github.com/HuanyuRen/ev-battery-supply-network-demonstration/releases/download/v5.0.0/IISE_Synthetic_Validation_v5.zip)** · [Release page](https://github.com/HuanyuRen/ev-battery-supply-network-demonstration/releases/tag/v5.0.0)

Use **IISE_Synthetic_Validation_v5.zip** under **Assets**. GitHub's automatic “Source code” archives contain only the repository files.

## What the package reproduces

The example uses a synthetic network whose size is based on four counts from Table 1. Its 206 fictitious firms correspond in number to the listed core firms. The catalogue contains 267 products and 30 input–output rules. All 5,432 directed links are simulated. The archive covers the synthetic validation in Appendix B, Table B1. It excludes the restricted transaction records and original empirical training implementation.

The archive includes the generator, training and ranking code, fixed inputs, output scores, training logs, target ranks, and a separate script for recomputing the metrics. See `Appendix_B_Synthetic_Validation.docx` and `README.md` inside the ZIP for the generation assumptions and evaluation protocol.

## Reproduce Table B1

Extract the ZIP. In a clean Python 3.13 environment, open a terminal in the extracted folder and run:

```text
python -m pip install -r requirements.txt
python verify_results.py --hashes
python run_experiment.py --inputs reference --out rerun
python verify_results.py --root rerun --compare reference --export rerun_table.csv
```

Compare `rerun_table.csv` with `Table_B1.csv`. The exact comparison uses the reference environment described in the archive. For other systems, see the instructions in the enclosed README.

**SHA-256 of IISE_Synthetic_Validation_v5.zip:** `69ee219861f5249ccfb157ac27945a06d4144b9ecbe22f059014385023539e70`
