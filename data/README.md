# Data

The counts matrix is **not committed** to this repository (it is ~403 MB uncompressed). It is
re-downloaded from GEO inside the notebook.

## Source

> Melms, J.C., Biermann, J., Huang, H. *et al.* (2021). A molecular single-cell lung atlas of
> lethal COVID-19. *Nature* 595, 114–119. https://doi.org/10.1038/s41586-021-03569-1

- GEO series: **GSE171524**
- Sample used: **GSM5226574** (`C51ctr` control sample)

## Obtaining the file

Run inside the notebook (or a shell), then point the load cell at the resulting path:

```bash
mkdir -p raw_counts
wget -O raw_counts/GSM5226574_C51ctr_raw_counts.csv.gz \
  "https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSM5226574&format=file&file=GSM5226574_C51ctr_raw_counts.csv.gz"
gunzip -f raw_counts/GSM5226574_C51ctr_raw_counts.csv.gz
```

Expected: a genes × cells CSV (~403 MB); the notebook transposes it to cells × genes
(6,099 cells × 34,546 genes).
