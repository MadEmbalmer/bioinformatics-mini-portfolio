# Bioinformatics Mini-Portfolio — Parisa Farrokhian

Two compact, end-to-end Python notebooks with synthetic data to demonstrate skills alongside my R work.

1. **01_rnaseq_pipeline.ipynb** — miniature RNA-seq DE workflow (QC, PCA, simple DE, volcano, heatmap).
2. **02_microbiome_pipeline.ipynb** — miniature microbiome pipeline (QC, CLR, PCA, simple DA, volcano).

Prepared for **Teesside MSc Bioinformatics** application.

## How to run
```
pip install -r requirements.txt
jupyter notebook
```

## Notes
- All data are synthetic (no privacy concerns).
- Discoveries in my R project are defined by **BH-FDR (q < 0.10)**; **ΔAICc** used descriptively.
