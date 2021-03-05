# March 2nd Assignment: Annotation Resources 

Completed March 5th, 2021
## Objective
Find an annotation dataset and answer questions about its structure and contents
## Time Duration 
Expected Time: 30 minutes 
Actual Time: 20 minutes 
## Procedure: 

### Activity 1
Once you have chosen an annotation dataset, determine the following:  
* Find out the following information:
* What sort of data is it? What sort of information does it offer us?
* When and where was it published? Was it published?
* Is this annotation set updated regularly or is it a static source?
* Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
* How is the data formatted and released? Does it exist in some sort of standard file format?
* What identifiers are associated with these annotations?
## Results 
### Activity 1
The database that I have chosen is the eggNOG database.
* eggNOG focuses on using phylogenetic data and sequence similarity to connect genes from various species into **orthologs**, groups of orthologous proteins. Given a unique identifier, these orthologs are further provided with functional annotation and phylogenetic analysis. The eggNOG database has proven to be very helpful in providing insight into species that contain unknown genes, whose function can now be inferred based on the ortholog it belongs to.<sup>1</sup>
* When the eggNOG database was created, it was published in January 2008 in _Nucleic Acids Research_.
* New versions of the dataset are periodically created, in which new genomes are added or new proteins are defined. The most recent version, eggNOG 5.0, was released in January 2019.<sup>1<\sup>
* All data for eggNOG can be found at /download/eggnog_5.0/
* For every taxonomic group within eggNOG, annotation data for eggNOG is downloaded in a tab-separated file (tsv) with appropriate columns that are annotated. The sequences are found in a .tar file. 
* Upon a query of a certain gene, the first identifier returned corresponds to the defined orthologous group that it belongs to. This ortholog group contains any genes from other species that are orthologous to the query. Upon further investigation, a unique identifier is also given to the gene itself, in the format of _NCBI taxonomic ID_._Ensembl Gene ID_. For example, the BRCA2 gene has an Ensembl gene ID of ENSP00000369497, and the Homo sapiens taxonomic ID is 9606. Therefore, the identifier for the BRCA2 gene in Homo sapiens is 9606.ENSP00000369497

## Conclusions 
The eggNOG database is a well-populated, well-defined annotation database that has provided important orthology data across numerous species 

# Citations 
1. Jaime Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernández-Plaza, Sofia K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas Rattei, Lars J Jensen, Christian von Mering, Peer Bork, eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated orthology resource based on 5090 organisms and 2502 viruses, Nucleic Acids Research, Volume 47, Issue D1, 08 January 2019, Pages D309–D314, https://doi.org/10.1093/nar/gky1085