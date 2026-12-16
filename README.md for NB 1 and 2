# Programming-for-Life-Sciences-Project-2
Analysis of p53 function and AEN gene expression in prostate adenocarcinoma (PRAD).

## Introduction

The aim of this project is to investigate the relationship between
TP53 mutation status and gene expression in human cancer. The gene
assigned to me is AEN, and my analysis focuses on prostate
adenocarcinoma (PRAD).

The p53 protein plays an important role in the cellular response to
DNA damage through the regulation of genes involved in cell cycle
arrest and apoptosis. Mutations in TP53 can interfere with these
mechanisms and alter the expression of genes regulated by p53.

Throughout this project, I wanted to determine whether AEN expression
differs between healthy and tumour tissues, and whether its expression
is associated with TP53 mutation status in prostate cancer.

## Data

The datasets used in this project originate from The Cancer Genome
Atlas (TCGA) and the Genotype-Tissue Expression (GTEx) Project.

The first dataset, `phenotype_raw_PRAD.csv`, contains clinical
information and sample characteristics for the PRAD cohort. It
requires several cleaning steps before it can be used to describe
the patients.

The second dataset, `expression_AEN_PRAD.csv`, contains gene
expression measurements across 12 cancer types, together with
information about TP53 mutation status. Unlike the clinical
dataset, the expression data are already processed and provided
on the log2(TPM + 0.001) scale.

The two datasets are independent and are used for different
purposes throughout the project.

## Notebook 01 - Clinical data and cohort description

The purpose of the first notebook is to understand the clinical
characteristics of the cohort before investigating gene expression.

I initially explored the raw dataset to identify inconsistencies
in the formatting, missing values and duplicated samples. I then
developed the `load_and_clean()` function to standardise the data,
extract patient identifiers, translate sample type codes and
convert follow-up duration from days to years.

Particular attention was given to distinguishing individual
patients from biological samples, since a single patient may
contribute more than one sample.

Once the data had been cleaned, I developed the `describe_cohort()`
function to summarise the clinical characteristics of the cohort.

The final PRAD clinical dataset contains 495 patients and 548
biological samples, including 496 tumour samples and 52 normal
tissue samples. The median follow-up duration is 2.5 years, and
10 sample records have a deceased vital status.

## Notebook 02 - AEN expression and TP53 mutation status

The second notebook focuses on the main biological question
of this project.

I first investigated how AEN expression varies across different
cancer types using the `expression_landscape()` function.
This provided an overview of the expression of AEN before
focusing specifically on prostate cancer.

Among the 12 cancer types studied, PRAD ranked eighth, with a
median expression value of 3.359 on the log2 scale.

I then performed two statistical comparisons. The first compared
AEN expression in prostate tumour samples with normal prostate
tissue, while the second compared TP53-mutant tumours with
TP53 wild-type tumours.

For both comparisons, I used a two-sided Mann-Whitney U test
with a significance threshold of 0.05. This approach was suitable
for the expression data because it does not require the values
to follow a normal distribution.

The first comparison showed that AEN expression was slightly
lower in tumour samples than in normal tissue. Although the
difference was statistically significant (p = 0.0229), the
difference between medians was relatively small (-0.100 on
the log2 scale).

A more pronounced difference was observed between TP53-mutant
and wild-type tumours. The median expression decreased by
0.533 log2 units in the mutant group compared with the
wild-type group, with a p-value of 7.29 × 10⁻⁸.

To visualise these results, I developed the `plot_comparison()`
function, which represents the three groups using boxplots
and individual sample points. I included the number of samples
below each group to make differences in group size easier
to identify.

Finally, the `run_analysis()` function combines the main
statistical results and determines the direction of the
expression change associated with TP53 mutation status.

## Code development and design choices

I developed the functions progressively, beginning with
draft cells where I explored the data and tested individual
operations before combining them into complete functions.

This approach helped me understand the role of each instruction,
check intermediate results and identify errors during the
development process.

One important design choice was to create a single
`compare_groups()` function for both statistical comparisons.
Since the two comparisons require the same statistical
operations, this structure avoids unnecessary repetition
and makes the function reusable.

I also made sure that samples with missing expression values
or missing group labels were excluded from the relevant
calculations. Tumours with an unknown TP53 status were
excluded from the mutant versus wild-type comparison.

The functions are documented using descriptive comments and
Google-style docstrings, including information about their
parameters and expected return values.

During development, I used the worked examples provided by
the course to check the accuracy of the functions before
applying them to my assigned datasets. All 40 automated
checks across the two core notebooks passed successfully.

## Running the project

The project was developed using Python in Google Colab.
The notebooks can also be opened in Jupyter Notebook.

The setup cells provided by the course retrieve the appropriate
datasets and worked examples from the course repository.
The data files are downloaded automatically if they are
not already available locally.

To reproduce the analysis, open the required notebook and
execute its cells in order, starting with the setup cell.

The main Python libraries used throughout the project are
Pandas, NumPy, Matplotlib and SciPy.

The clinical and gene expression notebooks can be executed
independently, as neither requires the output of the other.

## Conclusion

AEN expression was significantly lower in TP53-mutant prostate
tumours than in wild-type tumours (median difference of -0.533
on the log2 scale, p = 7.29 × 10⁻⁸), suggesting that AEN may be
positively regulated by p53.

However, this association alone cannot establish a direct
regulatory relationship or demonstrate that TP53 mutations
are the sole cause of the observed expression difference.

## Data sources and references

- The Cancer Genome Atlas (TCGA) Research Network.

- The Genotype-Tissue Expression (GTEx) Project.

- Vivian et al. (2017). Toil enables reproducible, open source,
  big biomedical data analyses. Nature Biotechnology,
  35, 314-316.

- Goldman et al. (2020). Visualizing and interpreting cancer
  genomics data via the Xena platform. Nature Biotechnology,
  38, 675-678.

- Ellrott et al. (2018). Scalable open science approach for
  mutation calling of tumor exomes using multiple genomic
  pipelines. Cell Systems, 6, 271-281.

- Liu et al. (2018). An integrated TCGA pan-cancer clinical
  data resource to drive high-quality survival outcome
  analytics. Cell, 173, 400-416.
