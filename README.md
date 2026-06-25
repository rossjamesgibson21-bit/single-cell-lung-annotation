# Single-Cell Lung Annotation

A single-cell RNA-seq workflow that takes raw 10x counts from a COVID-19 lung sample through
quality control, doublet removal, clustering, and **marker-based cell-type annotation** using
`scanpy` and `scvi-tools`.

The analysis annotates the cellular composition of one lung sample from the Melms et al. (2021)
COVID-19 lung atlas — identifying the major epithelial, endothelial, stromal, and immune
populations from unsupervised clusters via canonical lung marker genes.

## Dataset

- **Source:** Melms, J.C. *et al.* (2021). *A molecular single-cell lung atlas of lethal COVID-19.*
  *Nature* 595, 114–119. https://doi.org/10.1038/s41586-021-03569-1
- **Accession:** GEO [GSE171524](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE171524),
  sample **GSM5226574** (`C51ctr` control sample).
- **Dimensions:** 6,099 cells × 34,546 genes raw; ~5,300 cells after doublet removal and QC.

The counts matrix is **not committed** (see `data/README.md`); it is re-downloaded from GEO inside
the notebook.

## Workflow

1. **Load** raw 10x counts into an `AnnData` object (cells × genes).
2. **Doublet removal** with `scvi-tools` — an SCVI latent model followed by SOLO doublet classification.
3. **Quality control** — mitochondrial and ribosomal content, quantile-based gene/count thresholds.
4. **Normalisation** — total-count normalisation to 1e4 and log1p; full gene set retained in `.raw`
   for downstream marker access.
5. **Feature selection & embedding** — highly-variable genes, scaling, PCA, neighbour graph, UMAP.
6. **Clustering** — Leiden (resolution 0.5), yielding 21 clusters.
7. **Annotation** — `rank_genes_groups` (Wilcoxon) and a curated lung marker panel scored per
   cluster (dot-plot), then clusters mapped to cell-type labels.

## Cell types identified

Epithelial — **AT1, AT2, Ciliated, Secretory/Club, Basal**; structural — **Endothelial,
Fibroblast, Smooth muscle**; immune — **Macrophage, T cell, NK cell, Plasma cell, Mast**.

The 21 Leiden clusters resolve into these lineages, with several clusters per lineage (multiple
endothelial, macrophage, and fibroblast clusters) reflecting subtype structure at this resolution.
Consistent with lethal-COVID lung biology, the immune compartment is T-/NK-/macrophage-dominated
with B cells largely absent. Labels are presented as marker-supported assignments; a few clusters
(e.g. a mixed endothelial/secretory cluster) are lower-confidence, and the T-cell clusters are
identified primarily via `IL7R`, since T-cell receptor genes (`CD3D`/`CD3E`/`TRAC`) are
characteristically low-capture in 3′ scRNA-seq.

## Figures

![Annotated cell types](figures/umap_celltype.png)

![Marker dot-plot](figures/dotplot_markers.png)

## Running it

```bash
conda create -n sclung python=3.11 -y && conda activate sclung
pip install -r requirements.txt
jupyter notebook
```

`scvi-tools` (the doublet step) is compute-heavy and benefits substantially from a GPU; running the
notebook in a GPU runtime (e.g. Colab) is recommended. See `data/README.md` for obtaining the counts
matrix before running.

> **Reproducibility note.** Set `adata.raw = adata` on the full log-normalised matrix *before*
> subsetting to highly-variable genes — otherwise `.raw` holds only the HVG subset and marker genes
> outside it (e.g. `CD3D`, `EPCAM`) become unavailable at the annotation step.

## Tech stack

Python · scanpy · scvi-tools · anndata · leidenalg · pandas · NumPy · matplotlib

## Author

Ross Gibson — MSc Bioinformatics, University of Birmingham.

## Licence

MIT — see `LICENSE`.
