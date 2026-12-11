# Deep Generative Models for Single-Cell Oncology

This repository explores single-cell transcriptomics for personalised oncology. Single-cell RNA-seq measures gene expression across tens of thousands of cells. Data is high-dimensional, sparse and affected by technical and patient effects. We implement different methods such as PCA or variational autoencoders with count likelihoods (scVI) along with some others such as MrVI to obtain a low-dimensional latent space where cells can be clustered. 

The goal of this project is to assess how effectively deep generative latent spaces capture underlying transcriptional profiles and cell-type heterogeneity across breast cancer single cells while controlling for patient-level technical variation.

# Abstract

Breast cancer is treated according to its subtype (ER+, HER2+ or TNBC), but single-cell RNA-seq data mix biological signal with patient-specific and technical variation. We assess how well low-dimensional latent spaces preserve cell-type structure while mixing cells across patients. Using the Wu et al. (2021) breast cancer atlas (100,064 cells from 26 primary tumours), we built a leak-free protocol: 5 patient-level folds stratified by subtype, 2,500 highly variable genes selected on training cells only (plus ESR1, PGR and ERBB2), and 10 latent dimensions for every model. We compared a PCA baseline with scVI (with and without patient as batch), LDVAE, MrVI and scANVI. Each model was scored on the test patients' cells with the scib-metrics benchmark for biological conservation (ARI, NMI, cell-type silhouette) and patient mixing (iLISI, BRAS, k-NN patient entropy). MrVI's cell-state latent *u* gave the best biological conservation (ARI 0.658 ± 0.116, NMI 0.797 ± 0.036, silhouette 0.715 ± 0.014), followed by scANVI, which is trained with the cell-type labels. PCA had the lowest ARI (0.558 ± 0.057). scVI with patient as batch mixed patients best (entropy 0.286 ± 0.054, highest iLISI and BRAS). In that scVI latent, immune and stromal cells mix across patients, while cancer epithelial cells stay patient-specific. Fold-to-fold variance is large, so with only 26 patients the differences between models must be read with caution.

# How to reproduce the results

Follow these steps, in order, to reproduce every figure and table of the poster.

## Environment

Python 3.12 was used for every notebook except `LDVAE.ipynb`, which was run with Python 3.11. From the project root:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Versions used:
- `scVI.ipynb`: scvi-tools 1.5.2.
- `LDVAE.ipynb`: scvi-tools 1.4.2.

A GPU is recommended for scVI, LDVAE and MrVI. `scVI.ipynb` can run in Google Colab: its first cell installs the packages, clones the repo and downloads the data. On Apple silicon, use the CPU rather than the MPS backend.

## Data

The dataset is the Wu et al. (2021) breast cancer atlas from [CELLxGENE](https://cellxgene.cziscience.com/collections/65db5560-7aeb-4c66-b150-5bd914480eb8): 100,064 cells, 26 patients, raw counts. The `.h5ad` file (about 850 MB) is gitignored. Download it to `data/wu_2021_breast_cancer.h5ad` with:

```bash
python -c "from src.data import download_from_cellxgene; download_from_cellxgene()"
```

Run it from the project root. This step is optional: `D.load_adata()` in `src/data.py` downloads the file the first time it does not find it. It also finds the file at `../wu2021_brca.h5ad` or `./wu2021_brca.h5ad`.

## Patient-level splits

`data/splits.parquet` is already included. It assigns every patient to a fold: 5 folds, stratified by subtype, with no patient in both train and test. Every model notebook reads this file through `src/data.py`, so all models use the same folds. The split logic (seed 42) is in `src/splits.py`.

## Run the notebooks

All notebooks are in the project root. They import `src` and read `models/` relative to the working directory, so run them from the project root. Run each one top to bottom. The trained models are already included in `models/`, so `Comparison.ipynb` can be run directly without retraining. Every model notebook does the same steps for each of the 5 folds:
1. Select HVGs on the train cells (`src/hvg.py`). Defaults to 2500
2. Fit the model.
3. Embed the test patients.
4. Score them with `src/metrics.py`.

| Order | Notebook | What it produces |
|---|---|---|
| 1 | `EDA.ipynb` | Data overview; cells per patient and cell-type composition (poster figure `celltype-EDA.png`) |
| 2 | `PCA.ipynb` | Choice of the number of HVGs (poster figure `hvg_choice.png`) and of 10 latent dimensions; PCA 5-fold metrics; PCA UMAP (poster figure `pca_umap.png`) |
| 3 | `scVI.ipynb` | PCA, scVI without batch and scVI with batch = patient over the 5 folds; scVI UMAP (poster figure `scvi_umap.png`) |
| 4 | `LDVAE.ipynb` | LDVAE and LDVAE with positive, sparse loadings over the 5 folds (poster figure `ldvae_latent_subtype.png`) |
| 5 | `MrVI.ipynb` | MrVI over the 5 folds (latent *u* on test patients), *u* vs *z* comparison, UMAPs of both latents (poster figures `mrvi_umap.png` and `MrVi.png`) |
| 6 | `SCANVI.ipynb` | scANVI (no batch) over the 5 folds, trained with the cell-type labels; test cells embedded without labels; scANVI UMAP (poster figure `scanvi.png`) |
| 7 | `Comparison.ipynb` | Loads every model, runs the scib-metrics benchmark per fold and computes the mean ± std over the 5 folds (poster table and figure `comparison_fold1.png`) |

Expected runtime: PCA takes minutes on a CPU. Each deep model trains 5 times, once per fold.

## Poster table: where each row comes from

Each row is the mean ± std over the 5 folds, computed on the test patients' cells. The ARI, NMI and ASW columns come from the benchmark output of `Comparison.ipynb`. The patient entropy column comes from each model's own notebook:

| Row | Source of the patient entropy |
|---|---|
| PCA, scVI (no batch), scVI (batch = patient) | 5-fold summary table printed in `scVI.ipynb` |
| LDVAE | 5-fold summary table printed in `LDVAE.ipynb` |
| MrVI | Printed output of the cross-validation cell in `MrVI.ipynb` ("u on TEST patients") |
| scANVI | Not computed |

## Build the poster

Building the poster needs a TeX installation with LuaLaTeX and `latexmk`, plus the Raleway and Lato fonts.

```bash
cd poster
make
```

The output is `poster/poster.pdf`. The figures it uses are in `poster/figures/`; copy any regenerated figure there before rebuilding.

# Project structure

```
.
├── data/
│   ├── splits.parquet               # patient → fold assignment (5 folds, stratified by subtype)
│   └── wu_2021_breast_cancer.h5ad   # dataset (downloaded, gitignored)
├── src/
│   ├── data.py                      # data download and loading
│   ├── splits.py                    # patient-level fold generation
│   ├── hvg.py                       # train-only highly variable gene selection
│   └── metrics.py                   # evaluation metrics
├── poster/                          # LaTeX source, figures and compiled poster.pdf
├── models/                          # trained models for every fold (PCA, scVI, LDVAE, MrVI, scANVI)
├── EDA.ipynb                        # exploratory data analysis
├── PCA.ipynb                        # baseline, HVG and latent-size selection
├── scVI.ipynb                       # scVI with and without patient as batch
├── LDVAE.ipynb                      # linear-decoder VAE and gene-program interpretation
├── MrVI.ipynb                       # MrVI, u vs z latents
├── SCANVI.ipynb                     # semi-supervised scANVI
├── Comparison.ipynb                 # scib-metrics benchmark across all models
├── requirements.txt
└── README.md
```
