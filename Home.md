# Welcome  

Welcome to the metagenomics wiki! This documentation describes the open source metagenomics workflows released in v1.0, which were tested to run offline on CentOS. Please feel free to run v1.0 as the latest tested release, and you can revisit this repository in March 2019 to check out the next release.

The initial installation will create and activate your environment (see [Install](https://github.com/signaturescience/metagenomics/wiki/1.-Install)), and the offline setup will download all the files, databases, and biocontainers needed for operation on an air-gapped system (see [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup)). The documentation for each of the workflows is available in the order they are intended to be run - read filtering, assembly, comparison, taxonomic classification. In each of these wiki pages, you will learn how to properly create custom configuration ("config") file(s) which will specify your data, parameters, and rules to run offline. It is important to note that without creating a config file for each workflow, snakemake will look to the "online" default config files and crash. Future releases will allow for online execution of the workflows, but this is not included in v1.0.

The architecture of these metagenomics workflows utilizes snakemake to execute containerized tool(s) for each analysis. The workflows described in this documentation have been updated and tested with the a set of paired-end (FASTQ) reads from a subset of data described in Shakya et al. 2013<sup>1</sup> and its associated adapter file. These files are used as an example to run through each workflow as described in the following pages of wiki documentation. We highly encourage that you first run through the workflows with the datasets (listed below) and parameters as specified in each of the workflow pages before using your own datasets and parameters.

## Datasets Downloaded in the [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup):
* `SRR606249_subset10_1_reads_fastqc.zip` (forward PE illumina reads)<sup>1</sup>
* `SRR606249_subset10_2_reads_fastqc.zip` (reverse PE illumina reads)<sup>1</sup>
* `illumina-adapters.fa` (the adapter file)

<sup>1</sup> These data sets represent a 10% subset of complete Shakya SRR606249 paired-end reads. For more information about this data, please see the original publication: Shakya, M., C. Quince, J. H. Campbell, Z. K. Yang, C. W. Schadt and M. Podar (2013). "Comparative metagenomic and rRNA microbial diversity characterization using archaeal and bacterial synthetic communities." Environ Microbiol 15(6): 1882-1899.

## Workflows Tested in an Air-Gapped System: 
* Read Filtering and Quality Trimming (see [Read Filtering](https://github.com/signaturescience/metagenomics/wiki/3.-Read-Filtering))
* Metagenome Assembly (see [Assembly](https://github.com/signaturescience/metagenomics/wiki/4.-Assembly))
* Multi-Sample Comparisons (see [Comparison](https://github.com/signaturescience/metagenomics/wiki/5.-Comparison))
* Taxonomic Classification (see [Taxonomic Classification](https://github.com/signaturescience/metagenomics/wiki/6.-Taxonomic-Classification))

![](https://github.com/signaturescience/metagenomics/blob/master/workflows/Overview_Flowchart.png)

We encourage you to report [issues](https://github.com/signaturescience/metagenomics/issues) as you work through the installation, setup, and workflows as described in this documentation. This is valuable feedback for our developers to receive, and we will respond to issues as soon as we can! Enjoy! 