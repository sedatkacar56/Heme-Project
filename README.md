# Single-Cell RNA-seq Analysis: WT vs Heme-Treated Rat Lung

> **Platform:** PARSE Biosciences (split-pool barcoding)
> **Species:** *Rattus norvegicus*
> **Tissue:** Lung
> **Condition:** Wild-type (WT) vs 4-week heme treatment (every other day)

---

## Background

Heme, the iron-containing component of hemoglobin, is released during hemolysis and
can directly injure vascular endothelium. This project uses single-cell RNA sequencing
to characterize how heme treatment remodels the lung cell landscape, with a focus on
**endothelial cell subtypes** — particularly general capillary (gCap) populations.

---

## Experimental Design

| Sample | Condition | Sex | Platform |
|--------|-----------|-----|----------|
| Sample 1 | Wild-type (WT) | Male | PARSE Mega |
| Sample 10 | Heme-treated | Male | PARSE Mega |

- **Treatment:** Heme, 4 weeks, every other day
- **Preprocessing:** `split-pipe` v1.5.1
- **Integration:** Reciprocal PCA (RPCA) via Seurat

---

## Analysis Workflow

```
Raw PARSE data (split-pipe)
        ↓
Load & Merge Seurat objects (WT + Heme)
        ↓
RPCA Integration
        ↓
Cell Type Annotation (label transfer from rat lung reference)
        ↓
Downsample for balanced comparison
        ↓
Endothelial Cell Subset (EndoHeme)
  → Re-integration
  → Subtype annotation (gCapC, gCapD, gCapB, ELET ...)
        ↓
Differential Expression: Heme vs WT
  → gCapC
  → gCapD
        ↓
Visualization (UMAPs, DotPlots, Contingency Tables)
```

---

## Files

| File | Description |
|------|-------------|
| `heme_wt_singlecell.Rmd` | Main analysis notebook |
| `heme_wt_singlecell.html` | Rendered output (knitted report) |

---

## Key Results

- Identified major lung cell populations in both conditions
- Endothelial cells were subtyped using a validated rat lung reference
- **gCapC** and **gCapD** show transcriptional changes in response to heme
- Proliferating endothelial cells (Mki67+) tracked across conditions

---

## Requirements

```r
# Core
library(Seurat)       # >= 4.0
library(ggplot2)
library(dplyr)
library(patchwork)
```

> Custom wrapper functions used in this analysis are part of an in-house R package.
> The core Seurat logic is documented inline within the Rmd.

---

## Data Availability

Raw and processed data are not available because it has been published yet
Contact: sedatkacar56@gmail.com

---

## Citation

If you use this analysis or code, please cite:

> github/sedatkacar56

---

*Analysis performed at Indiana Unviersity
