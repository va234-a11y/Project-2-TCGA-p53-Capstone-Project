# Project-2-TCGA-p53-Capstone-Project

## Does ZMAT3 respond to p53 loss in liver cancer?
Gene: *ZMAT3*
Cancer type: LIHC 

My project questions focuses on if the expression of one gene responds to the loss of p53 function in human tumours and also look at the direction. 
When p53 is lost, the expression can increase, decrease or stay the same. If there is a decrease, then it is a direct p53 target as it is switched on by p52. If the expression, goes up, then it is a proliferation gene. 
This project uses patient data to compare gene expression between tumours that have a TP53 mutation and wild types. 
My particular gene is ZMAT3 and my cancer type is LIHC.

### How to run notebook
Google Colab 
1. Go to colab.research.google.com and choose File → Open notebook → GitHub.
2. Paste repository's URL and pick a notebook.
3. Run everything in order with Runtime → Run all.

### One-sentenced result 
In liver hepatocellular carcinoma, the expression of ZMAT3 is lower in TP53-mutant than in the wild type tumours with a median difference of -0.41 log2 units, two sided Mann-Whitney p-value of 5.5. x 10^-7 and n=107 vs 249; this is consistent with ZMAT3 being a p53 target gene that loses expression when p53 is lost. 


## Method 

Notebook 1 is about cleaning the cohort. In this notebook: 
* turns missing values into NaN
* takes patient ID from 12 characters of TCGA barcode
* translates sample type code
* Changes follow up days into years
* removes any duplicate samples
```describe_cohort``` calculates the six measures seen in Table 1


Notebook 2 is the main analysis where: 
* ```expression_landscape``` returns the median ZMAT3 expression for each tumour type
* ```compare_groups``` is a function that uses two-sided Mann-Whitney U tests to test between two groups- normal vs tumour, and TP53 mutant vs TP53 wild-type.
* ```plot_comparison``` takes the data from normal_tissue, TP53 wild and mutant tumours on one axis with each point representing a sample in a box plot.
* ```run_analysis``` runs the whole analysis from the expression file and comes up with a final verdict.




