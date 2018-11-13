# Online Setup

The setup is essential to successfully execute the metagenomics pipeline in an air-gapped system. It is assumed that you have completed the **Install** directions, including the creation and activation of your _**(metag)**_ environment.   
  
When running the Online setup, you may specify which workflow you wish to download the files and dependencies, or they can be downloaded all at once (see workflow_setup_options). NOTE: The offline set command must be executed from the "workflows/" directory. 
 
## Offline setup command:
> $python download_offline_files.py --workflow {workflow_setup_options}

### workflow_setup_options:
    > test_files            |downloads the Shakya subset 10 data sets  
    > read_filtering        |downloads the adapter file, bio-containers, and creates singularity images  
    > assembly              |downloads bio-containers, and creates singularity images
    > comparison            |downloads bio-containers, and creates singularity images  
    > tax_classification    |downloads bio-containers, and creates singularity image  
    > all                   |downloads all files, bio-containers, and creates images for all the workflows 

Once you have successfully finished the offline set up, you have all the fines and images needed to proceed executing each workflow in an air-gapped system. 

### Quick Check Before Proceeding: 

In order to proceed to the **Read Filtering** workflow in an offline environment, you should have executed the set up with the _test_files_ **_then_** the _read_filtering_ flags, **OR** the _all_ flag. **IMPORTANT:** If you selected to run the first option (_test_files_ then _read_filtering_), you will have to re-run the online setup with the _assembly_ flag before proceeding to the assembly workflow, then again with the _comparison_ flag before proceeding to the comparison workflow.

