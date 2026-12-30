# Differential Expression in Human Islets (GSE25724)

GEO2R/limma comparison of pancreatic islet expression profiles from donors with type 2 diabetes and non-diabetic donors.

## Dataset and groups

[GSE25724](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25724) contains 13 Affymetrix HG-U133A samples.

| Condition | GEO samples | n |
| --- | --- | ---: |
| Non-diabetic | GSM631755, GSM631756, GSM631757, GSM631758, GSM631759, GSM631760, GSM631761 | 7 |
| Type 2 diabetic | GSM631762, GSM631763, GSM631764, GSM631765, GSM631766, GSM631767 | 6 |

## Analysis

GEO2R on GPL96 used limma. Its generated script assigns non-diabetic samples to **Treatment**, diabetic samples to **Control**, and tests **Treatment - Control**. Positive log2 fold change therefore means higher expression in non-diabetic islets; negative means higher expression in diabetic islets. P-values were adjusted with Benjamini-Hochberg FDR; significance is adjusted p < 0.05, with no fold-change cutoff.

## Results

The full [GEO2R results table](GSE25724.top.table.tsv) contains 22,283 probes. **5,947 probes** have FDR-adjusted p < 0.05. Leading rows from the table:

| Probe | Gene symbol | log2 FC (non-diabetic - diabetic) | FDR-adjusted p |
| --- | --- | ---: | ---: |
| 218692_at | SYBU | 1.894 | 0.00430 |
| 220296_at | — | -0.837 | 0.00641 |
| 211465_x_at | FUT6 | -1.040 | 0.00641 |
| 217724_at | SERBP1 | 1.722 | 0.00641 |
| 201145_at | HAX1 | 0.960 | 0.00641 |
| 207098_s_at | MFN1 | 1.951 | 0.00641 |
| 200597_at | EIF3A | 1.113 | 0.00681 |
| 216241_s_at | TCEA1 | 1.927 | 0.00786 |
| 215577_at | — | -1.042 | 0.00786 |
| 201894_s_at | SSR1 | 1.816 | 0.00786 |

## Volcano plot

![Volcano plot for all 22,283 GSE25724 probes](GSE25724_volcano.svg)

The x-axis is log2 fold change (non-diabetic minus diabetic); the y-axis is -log10(raw p-value). Red and blue points meet FDR < 0.05 and indicate the direction of change; gray points do not meet that FDR threshold. The dashed line marks raw p = 0.05.

## Interpretation and caveats

The significant probes show changes in both directions. SYBU is higher in non-diabetic islets, while FUT6 is higher in diabetic islets. IAPP is also higher in non-diabetic islets (log2 fold change 3.547, FDR-adjusted p 0.0095). These are associations in a small observational study (7 versus 6 donors), not evidence of causation. Results are probe-level, some probes lack gene symbols, and this basic GEO2R model does not adjust for donor covariates such as age or sex. Validate candidates independently.

## References

- [GSE25724 study record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25724)
- [GEO2R limitations and caveats](https://www.ncbi.nlm.nih.gov/geo/info/geo2r.html#limitations)
# Differential Expression in Human Islets (GSE25724)

GEO2R/limma comparison of pancreatic islet expression profiles from donors with type 2 diabetes and non-diabetic donors.

## Dataset and groups

[GSE25724](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25724) contains 13 Affymetrix HG-U133A samples. All samples were included in the comparison.

| Condition | GEO samples | n |
| --- | --- | ---: |
| Non-diabetic | GSM631755, GSM631756, GSM631757, GSM631758, GSM631759, GSM631760, GSM631761 | 7 |
| Type 2 diabetic | GSM631762, GSM631763, GSM631764, GSM631765, GSM631766, GSM631767 | 6 |

## Analysis

Analysis was run in [GEO2R](https://www.ncbi.nlm.nih.gov/geo/geo2r/?acc=GSE25724) on GPL96 using limma. GEO2R's generated R script assigns the non-diabetic samples to **Treatment** and the diabetic samples to **Control**, then tests **Treatment - Control**. Therefore, positive log2 fold change means higher expression in non-diabetic islets; negative means higher expression in diabetic islets. P-values were adjusted by FDR (Benjamini-Hochberg); the significance threshold is adjusted p < 0.05, with no fold-change cutoff. GEO2R's displayed results table contains its top 250 probes (sorted by B statistic), not the full table.

## Results: leading probes

The 10 leading rows from GEO2R's top table are shown below. Values are probe-level; blank symbols indicate no symbol was supplied in the displayed annotation.

| Probe | Gene symbol | log2 FC (non-diabetic - diabetic) | FDR-adjusted p |
| --- | --- | ---: | ---: |
| 218692_at | SYBU | 1.894 | 0.00430 |
| 220296_at | — | -0.837 | 0.00641 |
| 211465_x_at | FUT6 | -1.040 | 0.00641 |
| 217724_at | SERBP1 | 1.722 | 0.00641 |
| 201145_at | HAX1 | 0.960 | 0.00641 |
| 207098_s_at | MFN1 | 1.951 | 0.00641 |
| 200597_at | EIF3A | 1.113 | 0.00681 |
| 216241_s_at | TCEA1 | 1.927 | 0.00786 |
| 215577_at | — | -1.042 | 0.00786 |
| 201894_s_at | SSR1 | 1.816 | 0.00786 |

All 250 probes in GEO2R's displayed top-250 table have adjusted p < 0.05. This is not the total number of significant probes across the full dataset; download GEO2R's full table for that count.

## Volcano plot

[Open GEO2R for GSE25724](https://www.ncbi.nlm.nih.gov/geo/geo2r/?acc=GSE25724), assign the groups above, then open **Visualization → volcano**. The plot is interactive in GEO2R; the page does not preserve the current group assignments in a shareable URL.

## Interpretation and caveats

The top results include probes with positive and negative fold changes, so the expression differences are not all in one direction. For example, SYBU is higher in non-diabetic than diabetic islets in this contrast, while FUT6 is higher in diabetic islets. These are associations in a small observational study (7 versus 6 donors), not evidence that diabetes causes each change. The analysis is probe-level, some probes lack a gene symbol, and the basic GEO2R model does not adjust for donor covariates such as age or sex. Interpret candidate genes cautiously and validate independently.

## References

- [GSE25724 study record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25724)
- [GEO2R limitations and caveats](https://www.ncbi.nlm.nih.gov/geo/info/geo2r.html#limitations)
