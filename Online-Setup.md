# Online Setup

The setup is essential for successful execute the metagenomics pipeline in an air-gapped system. It is assumed that you have completed the install, including the creation and activation of your _**(dahak)**_ environment. When running the Online setup, you may specify to download the files and dependencies specific to each workflow, or they can be downloaded all at once (see workflow_setup_options). NOTE: The offline set command must be executed from the "workflows/" directory. 
 
## Offline setup command:
> $python download_offline_files.py --workflow {workflow_setup_options}

### workflow_setup_options:
    > test_files            |downloads the Shakya subset 10 data sets  
    > read_filtering        |downloads the adapter file, bio-containers, and creates singularity images  
    > assembly              |downloads bio-containers, and creates singularity images
    > comparison            |downloads bio-containers, and creates singularity images  
    > tax_classification    |downloads bio-containers, and creates singularity image  
    > all                   |downloads all files, bio-containers, and creates images for all the workflows 

Once you have successfully finished the offline set up, you have all the fines and images needed to proceed executing each workflow in an air-gapped system. (Quick Check: To proceed to the **Read Filtering** workflow, you should have executed the this set up with the _test_files_ **_and_** the _read_filtering_ flags, or the _all_ flag).
