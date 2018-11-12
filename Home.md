
# Welcome -VERY ROUGH DRAFT  

Welcome to the metagenomics wiki. This documentation describes the updated features that have been incorporated which allows offline execution of the metagenomics workflows. There are some new procedures to follow that will allow you to successfully execute the biocontainers and snakemake capabilities offline in Debian based systems. After the initial install and pull from the metagenomics git (see old documentaiton? ), you are ready to begin.  

Prior to running in an air-gapped system, you must run the Online Setup. This will download all the files, databases, and biocontainers needed to run through the workflows. Once this is complete you are ready to begin working in your airgapped system.  (SEE Online Setup documentation)  

The architecture of this metagenomics workflow utilizes snakemake to execute containerized tool(s) that conduct the following analysis categories, which from here on out are referred to as workflows:  
* Read Filtering  
* Metagenome Assembly, Alignment, and Variant Calling  
* Multi-Sample Comparisons
* Taxonomic Classification

The integration of snakemake allows for a user friendly implementation of multiple analysis tools for every workflow. To successfully execute each of the different workflows, you must first create a custom config file, which specifies your data, parameters, and rules to run in an air-gapped system. This config file and how to create it for your needs is further described in the following workflow documentation. It is important to note that Without properly creating a config file for each workflow, snakemake will look to the "online" default config files and crash. 


Other info to include: 
* Size requirements?

This has been tested with the Shakya (subset 10) datasets paired end .fq.gz files with the adapter file. etc... in progress

* Benchmark data?
 
