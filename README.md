# Do protein language model embeddings recover human GPCR class and pharmacological neighbourhoods?

Reproducible benchmark by **Ayesha Sayeed**. ESM-2 (35M) mean-pooled embeddings of 410 reviewed human non-olfactory GPCRs (UniProt, retrieved 2026-12-07), analysed with PCA/UMAP, cross-validated classification against composition and length baselines, a 200-shuffle permutation null, a length-confound check and a drug-target nearest-neighbour case study.

![UMAP](figures/fig1_umap_by_class.png)

## Key results
| Features (logistic regression) | Macro-F1 |
|---|---|
| ESM-2 35M embeddings | 0.982 +/- 0.004 |
| Dipeptide composition | 0.903 +/- 0.003 |
| Amino-acid composition | 0.672 +/- 0.023 |
| Length only | 0.403 +/- 0.007 |

Permutation null mean 0.165 (max 0.230), p = 0.005. Silhouette 0.045 (linearly separable, not compact clusters). Embedding PC1/PC2 correlate with length (rho 0.41 / 0.50). Neighbours of ADRB2, DRD2 and OPRM1 share ligand class; ADORA2A does not recover adenosine paralogues.

## Run
Open `02_gpcr_embedding_map.ipynb` in Google Colab and run all cells. Outputs go to `figures/`, `results/`, `data/`. Embeddings are cached in `data/`.

## Files
`data/` UniProt download and embeddings | `results/` tables, summary, environment | `figures/` Fig 1-3 | `manuscript_Article2_FINAL.docx` | `references.bib`

## Limitations
Mean pooling, one small model, labels from UniProt family text, human only, no ligand data used for training.

## Cite
See `CITATION.cff` and `references.bib`. License: MIT.
