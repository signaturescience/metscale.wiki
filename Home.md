# Welcome  

Welcome to the metagenomics wiki! This documentation describes the workflows released in v1.0, which were tested to run offline on CentOS, Red Hat, and Ubuntu. Please feel free to run v1.0 as the latest release, and you can revisit this repository in March 2019 to check out the next release.

The workflows described in this wiki utilize snakemake to execute containerized tools for the analysis of shotgun Illumina sequences from complex metagenomes. The initial installation will create and activate your environment (see [Install](https://github.com/signaturescience/metagenomics/wiki/1.-Install)), and the offline setup will download all the files, databases, and biocontainers needed for operation on an air-gapped system (see [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup)). The documentation for each of the workflows is available in the order that they are intended to be run - read filtering, assembly, comparison, and taxonomic classification. Within each workflow wiki page, you will learn how to properly create custom configuration ("config") files, which will specify your data, parameters, and rules to run offline. It is important to note that without creating a config file for each workflow, snakemake will look to the "online" default config files and crash. Future releases will allow for online execution of the workflows, but this is not included in v1.0.

The workflows described in this documentation have been tested with a set of paired-end Illumina reads from a subset of data described in Shakya et al. 2013<sup>1</sup>. Subsequent pages of this wiki describe the example files and their results after running through each workflow. We highly encourage users to run through the workflows with the example dataset and parameters as specified in each of the workflow wiki pages before using new datasets and parameters.

## Datasets Downloaded in the [Offline Setup](https://github.com/signaturescience/metagenomics/wiki/2.-Offline-Setup):
* `SRR606249_subset10_1_reads_fastqc.zip` (forward PE illumina reads)<sup>1</sup>
* `SRR606249_subset10_2_reads_fastqc.zip` (reverse PE illumina reads)<sup>1</sup>
* `illumina-adapters.fa` (the adapter file)

These data sets represent a 10% subset of the full Shakya et al. 2013 dataset (SRR606249)<sup>1</sup>. For more information about the full dataset, please see the original publication: 

<sup>1</sup> Shakya, M., C. Quince, J. H. Campbell, Z. K. Yang, C. W. Schadt and M. Podar (2013). "Comparative metagenomic and rRNA microbial diversity characterization using archaeal and bacterial synthetic communities." Environ Microbiol 15(6): 1882-1899.

## Workflows Tested in an Air-Gapped System: 
* Read Filtering and Quality Trimming (see [Read Filtering](https://github.com/signaturescience/metagenomics/wiki/3.-Read-Filtering))
* Metagenome Assembly (see [Assembly](https://github.com/signaturescience/metagenomics/wiki/4.-Assembly))
* Multi-Sample Comparisons (see [Comparison](https://github.com/signaturescience/metagenomics/wiki/5.-Comparison))
* Taxonomic Classification (see [Taxonomic Classification](https://github.com/signaturescience/metagenomics/wiki/6.-Taxonomic-Classification))

![](https://github.com/signaturescience/metagenomics/blob/master/workflows/Overview_Flowchart.png)

Please report [issues](https://github.com/signaturescience/metagenomics/issues) as you work through the installation, setup, and workflows as described in this documentation. This is valuable feedback for our developers to receive, and we will respond to issues as soon as we can! Enjoy! 