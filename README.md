# tcga-p53-capstone
## Does CCNB1 respond to p53 loss in lung squamous cell carcinoma (LUSC)?

**Gene:** CCNB1  **Cancer type:** LUSC (TCGA)

### How to run
1. Open the notebooks in Google Colab (or locally in VS Code).
2. Set `STUDENT_ID` in the setup cell to your assigned Sussex username.
3. Run each notebook from the top (Runtime → Restart and run all):
   `01_cohort_table`, then `02_p53_analysis`. The two notebooks use separate data files and can be run independently. Then run `03_extension` in order to view the full project extension.

### Notebooks
- `01_cohort_table.ipynb`: cleans the patient phenotype table and builds the
  cohort summary (Table 1).
- `02_p53_analysis.ipynb`: expression landscape across cancer types, the two
  statistical comparisons, the figure, and the assembled answer.
- `03_extension.ipynb`: Option C - determining whether tp53 holds in other tissues.

### Question
Does the expression of CCNB1 respond to loss of p53 function in human
tumours, and if so, in which direction?

### Answer
CCNB1 is higher in TP53-mutant lung squamous cell carcinoma than in
wild-type tumours (median difference +0.36 on the log2 scale, about
1.3-fold, p = 0.0035; 396 mutant vs 78 wild-type), which fits a
proliferation gene that the p53 checkpoint holds back and that is released
when p53 is lost, although the effect is moderate compared to the much
larger increase from normal lung to tumour (+4.14).

### Results at a glance
| Comparison | Groups (n) | Median difference (log2) | p-value |
|---|---|---|---|
| Tumour vs normal | 498 vs 288 | +4.14 | ~1e-117 |
| TP53 mutant vs wild-type (tumours) | 396 vs 78 | +0.36 | 0.0035 |

Both comparisons use a two-sided Mann-Whitney U test on log2(TPM + 0.001).
The tests show an association between CCNB1 expression and TP53 status;
they do not show that p53 acts on CCNB1 directly.

### Notes for markers (in all three Notebooks)
- In each function cell, the `# TODO - your turn` comment from the template
  is left in place to mark where my own work begins. The code beneath it in this cell is
  my own.
- Cells headed "Scratch cell" are my working, throwaway codes used to view data, outputs, and build      each function step by step before adding it to the above function cell. They are not part of the
  answer and are there merely to show my work (not for marking).

### Data and Citations
TCGA and GTEx data, processed with Toil (Vivian et al., *Nat Biotechnol* 2017) and accessed via Xena (Goldman et al., *Nat Biotechnol* 2020). Full citations are in the course's `00_start_here` notebook.
