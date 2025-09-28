# Bioinformatics Mini-Portfolio — Parisa Farrokhian

Prepared for **MSc** applications.

## Contents
- `microbiome_analysis.Rmd` — R Markdown (analysis code)
- `microbiome_analysis.html` — rendered report (quick to read)
- `presentations/` — project slides (PDFs)
- `figures/` — a few exported plots (PNG) for quick viewing
- `results/` — selected results tables (CSV)

## Project summary (Microbiome → IgA, Day 12 vs Day 20)
- **Design:** Mouse microbiome transfer study; outcome = **IgA**; groups: Control (n=8) vs PAT (n=7)
- **Features:** OTU (relative abundance), **family** metrics (richness/Shannon), and **alpha diversity**
- **Filtering:** Prevalence and zero-fraction gates; compositional checks (RA / CLR)
- **Models:** Linear models with **HC3** robust SEs; compare model with/without the feature (per OTU/family/alpha)
- **Multiplicity:** **Benjamini–Hochberg FDR** (discoveries at **q < 0.10**)
- **Information criterion:** **ΔAICc** reported **descriptively** (ranking/support) among q-significant features
- **Tests after filtering:** Day 12 = **133** OTUs; Day 20 = **145** OTUs; **total = 278**  
  *(FDR controlled within day.)*

## Key findings
- **Day 20** shows a stronger IgA–microbiome association than Day 12.
- **Alpha diversity (Day 20)** is a significant predictor of IgA (q-significant), with coherent OTU-level signals
  across **S24-7**, **Lachnospiraceae**, and **Ruminococcaceae**.
- Results are consistent across RA vs. presence/absence and CLR sensitivity checks.

## Notes
- Raw data are not included (restricted). Code, results, and figures are provided.
- Reproducibility: `sessionInfo()` is included in the Rmd.
