# Offline Setup

The following steps will assure you can properly execute the metagenomics pipeline in an air-gapped system. It is assumed that you have completed the install, including a pull of the latest version from the git (git clone https://github.com/signaturescience/metagenomics.git or git pull origin master) and have activated your (dahak) environment.


All the online files and dependencies for each workflow can be downloaded independently, or all at once (see workflow_setup_options). The offline set command should be executed in the _/workflows_ directory. 

 
## Offline setup command:
    >python download_offline_files.py --workflow {workflow_setup_options}


### workflow_setup_options:
    >test_files            |download default test files  
    >read_filtering        |downloads adapter reads, containers, and creates singularity images  
    >assembly              |downloads containers, and creates singularity images  
    >comparison            |downloads containers, and creates singularity images  
    >tax_classification    |downloads containers, and creates singularity image  
    >all                   |downloads files and images for all the workflow setups  

Once you have successfully finished the offline set up, you are ready to proceed into an air-gapped system to run the workflows. 