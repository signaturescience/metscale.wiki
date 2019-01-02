
# Welcome  

Welcome to the metagenomics wiki! This documentation describes updated features that have been incorporated into the metagenomics workflows. New additions include the ability to execute workflows offline and the ability to run on CentOS. To do this, you will first need to complete the initial installation to create and activate your environment (see [Install](https://github.com/signaturescience/metagenomics/wiki/1.-Install)). Then, you must run the offline setup which will download all the files, databases, and biocontainers needed to run through the workflows in an air-gapped system. (see [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup)). Lastly, you will need to follow the documentation for each of the workflow pages in the order they are listed - read filtering, assembly, comparison. In each of these wiki pages, you will learn how to properly create configure file(s) which will specify your data, parameters, and rules to run offline. It is important to note that without creating a config file for each workflow, snakemake will look to the "online" default config files and crash. 

The architecture of these metagenomics workflows utilizes snakemake to execute containerized tool(s) for each analysis. The workflows described in this documentation have been updated and tested with the a set of paired-end (FASTQ) reads from a subset of data described in Shakya et al. 2013<sup>1</sup> and its associated adapter file. These files are used as an example to run through each workflow as described in the following pages of wiki documentation. We highly encourage that you first run through the workflows with the datasets (listed below) and parameters as specified in each of the workflow pages. The use of other files and parameters is encouraged, but has not been fully tested yet by developers. 

## Datasets Downloaded in the [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup):
* `SRR606249_subset10_1_reads_fastqc.zip` (forward PE illumina reads)<sup>1</sup>
* `SRR606249_subset10_2_reads_fastqc.zip` (reverse PE illumina reads)<sup>1</sup>
* `TruSeq2-PE.fa` (the adapter file)

<sup>1</sup> These data sets represent a 10% subset of complete Shakya SRR606249 paired-end reads. For more information about this data, please see the original publication: Shakya, M., C. Quince, J. H. Campbell, Z. K. Yang, C. W. Schadt and M. Podar (2013). "Comparative metagenomic and rRNA microbial diversity characterization using archaeal and bacterial synthetic communities." Environ Microbiol 15(6): 1882-1899.

## Workflows Tested in an Air-Gapped System: 
* Read Filtering and Quality Trimming (see [Read Filtering](https://github.com/signaturescience/metagenomics/wiki/3.-Read-Filtering))
* Metagenome Assembly (see [Assembly](https://github.com/signaturescience/metagenomics/wiki/4.-Assembly))
* Multi-Sample Comparisons (see [Comparison](https://github.com/signaturescience/metagenomics/wiki/5.-Comparison))
* Taxonomic Classification (see [Taxonomic Classification](https://github.com/signaturescience/metagenomics/wiki/6.-Taxonomic-Classification))

![](https://github.com/signaturescience/metagenomics/blob/master/workflows/Overview_Flowchart.png)

We encourage you to report [issues](https://github.com/signaturescience/metagenomics/issues) as you work through the installation, setup, and workflows as described in this documentation. This is valuable feedback for our developers to receive, and we will respond to issues as soon as we can! Enjoy! 