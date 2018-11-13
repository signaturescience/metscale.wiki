
# Welcome  

Welcome to the metagenomics wiki! This documentation describes the updated features that have been incorporated to the metagenomics workflow. New additions include the execution of workflows via snakemake offline and the ability to run on a CentOS based system. To do this, you will first need to complete the initial install to create and activate your dahak environment (SEE: **Install**). Then, you must run the online setup which will download all the files, databases, and biocontainers needed to run through the workflows in an air-gapped system. (SEE: **Online Setup**). Lastly, you will need to follow the documentation for each workflow pages in this wiki to properly create a configure file(s) to which specifies your data, parameters, and rules to run offline. This config file and how to create it for your needs is further described in the following workflow documentation. It is important to note that Without properly creating a config file for each workflow, snakemake will look to the "online" default config files and crash. 

The architecture of these metagenomics workflows utilize snakemake to execute containerized tool(s) for each analysis. The workflows described in this documentation have been updated and tested with the a paired end, FASTQ, subset data set from Shakya et al. 2013<sup>1</sup> and it's associated adapter file. These same files are  in each of the documentation on each of the workflow pages. We highly encourage that you first run through the workflows with the data sets (listed below) and parameters as specified in each of the workflow pages. The use of other files and parameters is encouraged, but has not been tested yet my developers. 

## Data sets downloaded in the Online Setup:
* SRR606249_subset10_1_reads_fastqc.zip (forward PE illumina reads)<sup>1</sup>
* SRR606249_subset10_2_reads_fastqc.zip (reverse PE illumina reads)<sup>1</sup>
* TruSeq2-PE.fa (the adapter file)

## Workflows that have been tested in an air-gapped system: 
* Read Filtering and Quality Trimming (SEE: **Read Filtering**)
* Metagenome Assembly (SEE: **Assembly**)
* Multi-Sample Comparisons (SEE: **Comparison**)
* Taxonomic Classification (finalization of this workflow is in progress)

We encourage that you report issues as you work through the installation, setup, and workflows as described in this documentation. We will try to respond to these as soon as we can! Enjoy! 
 
<sup>1</sup> These data sets represent a 10% subset of complete Shakya SRR606249 paired end reads: Shakya, M., C. Quince, J. H. Campbell, Z. K. Yang, C. W. Schadt and M. Podar (2013). "Comparative metagenomic and rRNA microbial diversity characterization using archaeal and bacterial synthetic communities." Environ Microbiol 15(6): 1882-1899.
