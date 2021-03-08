# Homework 2: March 9th 2021
## Objective
Run a go::profiler enrichment analysis on a list of genes and analyze the results. 
## Time Duration 
Expected time: 20 minutes 

Actual time: 10 minutes 
## Procedure: 
### Activity 1
Run a g:profile enrichment analysis<sup>1</sup> on the given list of genes with the following parameters:

Data sources : Reactome, Go biologoical process, and Wiki pathways

Multiple hypothesis testing - Benjamini hochberg

Answer the following questions: 
* What is the top term returned in each data source?
* How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
* How many genes from our query are found in the above genesets?
* Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
* Which of the 4 ovarian cancer expression subtypes do you think this list represents?
* Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?
## Results 
### Activity 1
* What is the top term returned in each data source?
  * The top terms were as follows:
    * Reactome: Immune System
    * GO::BP: Immune System
    * Wiki pathways: Allograft Rejection 
* How many genes are in each of the above genesets returned?
  * Reactome Immune System: 2116 genes
  * GO::BP Immune System: 2326 genes
  * Wiki pathways Allograft Rejection: 89 genes 
* How many genes from our query are found in the above genesets?
  * Reactome: 222 overlap genes
  * GO::BP: 283 overlap genes 
  * Wiki pathways: 33 overlap genes 
* Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
  * Only the genes returned for Reactome and GO Biological Processes were altered, fewer genes were reported. The Wiki Pathways results remained unchanged. 
* Which of the 4 ovarian cancer expression subtypes do you think this list represents?
  * As published by Koshiyama et al.<sup>2</sup>, the four ovarian subtypes are as follows:
    * mesenchymal 
    * immunoreactive 
    * proliferative 
    * differentiated
Based on the list that was presented from the enrichment analysis and the fact that the top genes were all correlated to immune response, I believe that the list best represents the immunoreactive subtype. 
*  The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?
    * TFEC is not annotated in any of the pathways in our g:profiler results. In g:profiler, it is associated with stimuli to response/stimuli 
  to stress. 
## Conclusions 
A g:profile enrichment analysis was performed on an input list of genes and the results were effectively analyzed to understand the associated biological pathways 

# Citations
1. Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369 [PDF].

2. Koshiyama M, Matsumura N, Konishi I. Subtypes of Ovarian Cancer and Ovarian Cancer Screening. Diagnostics (Basel). 2017;7(1):12. Published 2017 Mar 2. doi:10.3390/diagnostics7010012