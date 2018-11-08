# Welcome -VERY ROUGH DRAFT  

Welcome to the new homepage of the the metagenomics wiki. This documentation describes the updated features that have been incorporated which allows offline execution of the metagenomics workflows. There are some new procedures to follow that will allow you to successfully execute the biocontainers and snakemake capabilities offline in Debian based systems. After the initial install and pull from the metagenomics git (see old documentaiton? ), you are ready to begin.  

Prior to running in an air-gapped system, you must run the Online Setup. This will download all the files, databases, and biocontainers needed to run through the workflows. Once this is complete you are ready to begin working in your airgapped system.  (SEE Online Setup documentation)  

The architecture of this metagenomics workflow also utilizes snakemake to execute each of the analysis within a workflow. Because of this, you must have create a config file for each of your workflows, which specifies your data, parameters, and rules to run in an air-gapped system. Without updating your specification to this file, snakemake will look to the "online" default config files and crash. More on how to properly format your config is described in each workflow.  




Other information to include: 
* Size requirements ? 



