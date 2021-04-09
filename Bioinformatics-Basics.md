# General Course Prep and R Refresher: Bioinformatics Basics 

## Objective

Highlight the important concepts of the General Course Info: Bioinformatics Basics section. 

## Time Duration 

Exepcted Time: 20 minutes 

Actual time: 40 minutes 

## Procedure: 
Review the following sections of the Bioinformatics Basic section and make important notes: 
* Abstractions for Bioinformatics 
* Storing Data
* Bioinformatics Databases
* The NCBI Database and Services 
* Miscellaneous Databases for Bioinformatics 
* Data Integration 
* Expression Analysis 
* The NCBI GEO Gene Expression database
* Discovering Differentially Expressed Genes
* Multiple Testing and Significance 
## Results 

### Abstractions for Bioinformatics
* To compute with bioinformatics models, representations of data, semantics, operations and metrics need to be rigorously defined 
* Examples of abstractions include representation of a molecular property, or description of a function/role
* Common databases like STRING or Gene Ontology store bioinformatic abstractions
* To structure an abstraction you need to define labels and structure relationships
* _Numerically controlled vocabulary_ is a number that unique represents an item (i.e. the number of protons in the nucleus of a chemical element)
* An _ontology_ is a set of terms from a controlled vocabulary and a set of relationships between them 

### Storing Data
* Text files are a sufficient way to store data, but only for large projects. They are not suitable for large projects where several tasks may be automated
* Spreadsheets, while seeming efficient, also have many downsides. It is near impossible to program complex queries for data stored in spreadsheets. Spreadsheets also do not scale well
* Using R dataframes or lists to store data is a great method. You can keep data within a local R object, or connect it to a "real" database connection such as SQL. 
* MySQL is a free, relational database that is used worldwide. When combined with R, it is very powerful and one of the best methods for data storage 
### Bioinformatic Databases
* Database can refer to the actual data stored, but more generally a database is a layered system of components to store, update and retrieve information
* There are four main categories of users when using public database systems: Users, Applications, Information System, and Database Administrator
* The query system is the brain of the database. It evaluates all requests, translates into correct commands and subsets the data frame to retrieve the data 
* The storage management system is the beating heart. It is responsible to effect the actual transactions of data (adding/modifying/deleting). In order to implement a storage management that is clean and efficient, there are four requirements: Atomicity. Consistency, Isolation, Durability. Do not use databases that do not follow these requirements 
* Core data objects include index tables, stored procedures (scripts), data dictionary and statistics about table contents 
* Primary databases are archives of experiments. Secondary Databases curate compilations and interpretations. 
### The NCBI Databases and services
All tasks were completed in the section
### Miscellaneous Databases for Bioinformatics 
* Yeast has a very well maintained model organism database - a web resource dedicated to Saccharomyces cerevisiae. 
  * The database is called Saccharomyces Genome Database
  * Some of the information relates to the molecule itself, some relates to its relationship with other molecules. 
* The essence of the "new view" of molecular biology is the study of interactions 
  * Current bioinformatics is interested in assembling networks of relationships through protein-protein and other experiments 
  * Visualizing the results, however, is not trivial because of all the schematics involved in creating our visualization 
### Data Integration 
* Databases need identifiers for their records to unique refer to specific entities, cross-reference secondary aspects of a record, keep data stable over time, and track history of sequence updates
* various databases such as Refseq and Uniprot have created their own system of identifiers to capture entities 
* the integration challenge of identifiers between databases have been the single largest bottleneck in Bioinformatics
### Expression Analysis 
* In gene expression analysis, microarray experiments have almost been completely replaced by RNAseq experiments. 
* After sequencing samples and controls of suitably fragmented mRNA, reads are aligned to the reference genome. But to convert reads to counts of mRNA molecules, technology is always required. 
  * Also to convert reads to counts, they must be aligned to the genome and identify the gene from which each of them came from 
  * software exists to convert the mapped reads to counts, such as using the probabilistic model FPKM to reduce reads to transcripts. 
### The NCBI GEO Gene Expression database
* GEO is an international public repository that archives and freely distributes high-throughput gene expression and other functional genomics data sets. 
* he database not only provides access to data for tens of thousands of studies, but also offers various Web-based tools and strategies that enable users to locate data relevant to their specific interests, as well as to visualize and analyze the data.
### Discovering Differentially Expressed Genes 
* The GEO database provides tools to support differential expression analysis in datasets
* Hierarchical clustering shows genes with similar expression profiles through a gene tree for a GEO dataset
  * This is an expression "heatmap" which shows how individual genes are up/down regulated in the individual experiments of the dataset 
* the GEO2R tool supports detailed analysis and gene discovery. the quality of the samples are determined and then groups are defined and differential expression values are computed 
### Multiple Testing and Significance 
* The FamilyWise Error Rate is the probability of having at least one False Positive in a family of observations 
  * The Bonferroni correction is an example of such. it is simple, but very conservative. 
* The False Discovery Rate is the proportion of False Positives among the genes called Differentially Expressed 
  * The Benjamini and Hochberg is an example 
* Volcano plots can be used to determine which genes are "differentially expressed"
## Conclusions

The Bioinformatics Basics section was read, and important notes were highlighted. 

# References 

1. Main author: Boris Steipe; Modified: Ruth Isserlin. (n.d.). BCB420 - Computational System Biology. Retrieved January 21, 2021, from 
https://bcb420-2021.github.io/R_basics/