# Which genes switch on in breast cancer?

Tumour vs matched normal tissue in 30 TCGA-BRCA patients, in Python.

![Volcano plot](figures/volcano.png)

## Main findings
- 1,069 genes higher and 2,249 lower in tumour (padj < 0.05, at least two-fold change)
- Most significant higher genes: COL10A1, MMP11, SLC24A2, COL11A1, INHBA
- Most significant lower genes: NDRG2, FAM126A, CAPN11, ITPRIPL1, ADAMTS5

## Data
TCGA-BRCA STAR gene counts, open access, from the NCI GDC portal.
Sample list: results/samples_used.csv

## Method
Paired PyDESeq2 model (~patient + condition) with fold change shrinkage.
GO enrichment with GSEApy (Enrichr). Versions: pydeseq2 0.7.0, gseapy 1.3.2, pandas 3.1.2, numpy 2.4.6

## Limits
Bulk tissue, 30 patients, breast cancer subtypes not separated.
A changed gene is a candidate, not proof that it causes cancer.
