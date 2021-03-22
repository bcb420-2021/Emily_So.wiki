# Homework 3: March 23rd 2021
## Objective
Perform a gene-set enrichment analysis given genesets and a ranked gene list. Analyze the results 
## Time Duration 
Expected Time: 10 minutes 
Actual Time: 15 minutes 

## Procedure: 
### Activity 1

Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

* mesenchymal vs immuno rank file
* genesets from the baderlab geneset collection from March 1, 2021 containing GO biological process, no IEA and pathways.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation

Once the job is complete, answer the following questions:

* Explain the reasons for using each of the above parameters.
* What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
* What is its pvalue, ES, NES and FDR associated with it.
* How many genes in its leading edge?
* What is the top gene associated with this geneset.

## Results 
### Activity 1
A GSEA was successfully performed with the web server GenePattern<sup>1</sup>.
* Explain the reasons for using each of the above parameters.
  * maximum geneset size of 200 and minimum of 15 
    * the normalization is not very accurate for extremely small or extremely large gene sets. For example, for gene sets with fewer than 10 genes, just 2 or 3 genes can generate significant results. Therefore, in this analysis, we are ensuring that gene set sizes between 15 and 200 are included in the analysis 
  * gene set permutation 
    * This method is useful in this case as there are  too few samples to do phenotype permutations.
* What is the top gene set returned for the Mesenchymal sub type?
  * The top gene set is _"HALLMARK EPITHELIAL MESENCHYMAL TRANSITION"_
 What is the top gene set returned for the Immunoreactive subtype?
  * The top gene set is _"HALLMARK INTERFERON ALPHA RESPONSE"_
### Top genesets 
* **HALLMARK EPITHELIAL MESENCHYMAL TRANSITION**
  * What is its pvalue, ES, NES and FDR associated with it.
    * p-value: 0.0
    * ES: 0.8635254
    * NES: 2.5478907
    * FDR: 0.0
  * How many genes in its leading edge?
    * There are 145 genes in this geneset's leading edge.
* What is the top gene associated with this geneset?
    * The top gene is FBN1: fibrillin 1 
* **HALLMARK INTERFERON ALPHA RESPONSE**
  * What is its pvalue, ES, NES and FDR associated with it.
    * pvalue: 0.0
    * ES: -0.85694104
    * NES:-2.8467195
    * FDR: 0.0
  * How many genes in its leading edge?
    * There are 79 genes in its leading edge.
  * What is the top gene associated with this geneset?
    * The top gene associated with this geneset is PROCR: Protein receptor C

## Conclusions 
A GSEA (Gene set enrichment analysis) with a ranked gene list and input genesets was succesfully performed, and the resutls were interpreted.

# Citations 
1. Reich M, Liefeld T, Gould J, Lerner J, Tamayo P, Mesirov JP (2006) GenePattern 2.0 Nature Genetics 38 no. 5 (2006): pp500-501 doi:10.1038/ng0506-500.