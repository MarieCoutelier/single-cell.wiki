# Single-cell / Methods literature

## General

### Identifying cell populations with scRNASeq, Andrews and Hemberg

#### One-sentence summary

Review of methods towards "characterization of cell populations", up to hierarchical clustering and cluster validation - no word towards annotation, though the biological validation part is somehow about it

#### To note points

* Experimental design varies: ID rare cell pops: many cells at low cov; differences between similar pops: higher coverage, high sensitivity or specific approaches
* Good explanation of advantages of methods:
  * Droplet-based: cost-effective for high-throughput, but poorer mRNA capture efficiency; full-length possible
  * Microwell-based / combinatorial indexing: cell-specific barcode before fragmentation -> 3' 5' only
  * PCR plate-based methods: less cost-effective but higher detection rates
* 3-5' vs full-length advantages
* Curse of dimensionality: feature selection + dimension reduction
* Clustering: nice review of the approaches - not benchmarked yet
  * Many available on [ASAP](https://asap.epfl.ch)
* Biological characterization: no criteria, between cell-type an cell-state: transient differences in cell- state, e.g. cell-cycle stage, can have a larger effect on the global transcriptome than cell-type
  * To assess reliability: re-run, use different clustering methods, sub-sample
  * Linking to biological function: no automated procedure: GO, marker genes, functional assays (patch clamp), cross-species comparisons

## Projections / classifiers 

### scmap: projection of single-cell rna-seq data across data sets
Presented in Journal Club (Alexis) Nov 9

[Pubmed](https://www.ncbi.nlm.nih.gov/pubmed/?term=scmap%3A+projection+of+single-cell+rna-seq+data+across+data+sets)

#### One-sentence summary

#### To note points

### Moana: A robust and scalable cell type classification framework for single-cell RNA-Seq data

[BioRxiv](https://www.biorxiv.org/content/early/2018/10/30/456129)

#### One-sentence summary

Develop a SVM-based framework for single-cell classification, implemented in Python, validated on PBMC and pancreas data, including clustering, classification and validation methods

#### To note points

* Pre-smoothing of the data proves necessary for finer resolution
* Hierarchical classifier:
  * Broad classes then subclassifications
  * Allows use of more markers than highly-specific ones
  * Better time-wise

## Blah

### Manifold learning-based methods for analyzing single-cell RNA-sequencing data
Presented in Journal Club (Simon) Nov 12

[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S2452310017301877)


#### One-sentence summary

#### To note points

## [Trajectories](Trajectories)

-----

## Example
[Pubmed]()/[PDF]()

### One-sentence summary

### To note points