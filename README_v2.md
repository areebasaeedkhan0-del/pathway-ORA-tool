# Pathway Enrichment Analysis Pipeline

This project provides an automated Bioinformatics pipeline designed to map and analyze a custom Gene List (Foreground Genes) against functional pathways from a Gene Matrix Transposed (GMT) file. The pipeline performs Statistical Over-Representation Analysis (ORA) to identify which biological pathways are significantly enriched or over-represented within your provided experimental gene set.

---

## 📁 Repository Structure & Files

The project workspace consists of the following structure and essential files:

### 1. Input Files
* `input_genes.txt`: Contains your targeted experimental or target list of genes specified as Ensembl IDs (e.g., `ENSG000128`). This is referred to as the **Foreground Gene Set**.
* `pathways.gmt`: A standard Gene Matrix Transposed (GMT) database file mapping various biological pathway names (e.g., Apoptosis, Cell Cycle) to their corresponding known constituent genes.

### 2. Analysis Notebook
* `Untitled9.ipynb`: An automated Google Colab/Jupyter Notebook containing the core Python code pipeline. It handles data loading, parses files, runs the statistical metrics, and automatically saves charts.

### 3. Generated Outputs
* `pathway_enrichment.csv`: A structured table containing comprehensive statistical data for each pathway, including raw p-values, adjusted p-values, fold enrichment levels, and odds ratios.
* `leading_genes_per_pathway.csv`: Maps and extracts the exact individual genes causing the overlap between your input file and the pathway database (**Leading/Overlap Genes**).
* `top_pathways_barplot.png`: A clean horizontal bar graph plotting the enrichment metrics of top biological systems.
* `top_pathways_dotplot.png`: An advanced scatter/dot visualization illustrating pathway significance levels against overlapping gene counts concurrently.
* `pathway_gene_matrix.pdf`: A publication-ready heatmap report displaying a precise presence-absence clustering matrix of genes across respective pathways.

---

## ⚙️ How the Pipeline Operates

1. **Data Parsing:** The program dynamically extracts identifiers from `input_genes.txt` and aligns them with the structural entries inside `pathways.gmt`.
2. **Statistical Evaluation:** It maps a statistical contingency matrix for every process to evaluate whether the frequency of targeted foreground genes inside a pathway is higher than what would be expected purely by random chance (Hypergeometric Distribution Test).
3. **Metrics Computed:**
    * **p-value & adj_p_value:** Controls False Discovery Rates and verifies reproducibility.
    * **Fold Enrichment / Odds Ratio:** Measures the actual strength and statistical magnitude of the biological effect.
4. **Automated Plotting:** Implements Seaborn and Matplotlib frameworks to output automated graphs directly into your results folder.

---

## 🚀 How to Execute via Google Colab

1. Open your Google Colab instance and upload the notebook file `Untitled9.ipynb`.
2. In the left-hand file browser console, construct a directory folder named exactly `pathway_enrichment_results`.
3. Upload both of your raw input files (`input_genes.txt` and `pathways.gmt`) directly inside that newly created `pathway_enrichment_results` folder.
4. Select **Runtime -> Run All** from the top application bar. Your visualizations and data spreadsheets will immediately generate and save automatically inside your workspace!
