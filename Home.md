# FI-Impact R analysis

## Data sources

- **Features**  
    The file `features.csv` describes which columns are used in the analysis and how. See [documentation](Features).
- **Accelerator information**  
    Files `accelerators shorthand.csv` and `all indicators-Table 1.csv` contain information about accelerators.
- **Project information**  
    Files `fi-impact-export.txt` and `Final FIWARE Usage Assessment Scorecard.csv` contain information about projects.
- **Additional funding**
    Projects which obtained additional funding are listed with their unique identifiers in `additional-funding.txt`, one per line.

### Connectivity data sources

- partners [Nodes].csv
- Partners-Table 1.csv
- Projects-Table 1.csv

## Files

- Main file: run.R
- Functions: utility.R
- Data imports: import.R, partners.R
- Connectivity (project partners) computations: partners.R
- Binary (yes/no, etc) accelerator property computations: binary.R
- Correlations computations: correlations.R
- Boxplots for categories: boxplot.R
- Score overview tables and histograms: overview.R
- T-test computations: ttest.R