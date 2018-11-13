# Read Filtering

## Workflow Overview 

### Before You Begin:
The tools within this workflow perform read filtering, adapter trimming, and quality assessment of paired end Illumina reads. This workflow has been tested to run offline in an air-gapped system. To successfully replicate this, it is assumed that you first ran through the **Installation** and **Online Setup** pages of this documentation. You should also have your _metag_ environment activated (this can be done both online and offline). If you ran the Online setup with the _test_files_ and read_filtering_ flags, then you should have the following items in your directories: 

In the _workflow/_ directory:  
* SRR606249_subset10_2_reads.fq.gz (forward reads, downloaded with the _test_files_ flag)  
* SRR606249_subset10_2_reads.fq.gz (reverse reads, downloaded with the _test_files_ flag)  
* TruSeq2-PE.fa (adapter file, downloaded with the _read_filtering_ flag)  

In the _container_images/_ directory you should see the following singularity images that were created from the downloaded bio-containers when running the _read_filtering_ flag:  
* trimmomatic-0.36--5.simg
* fastqc-0.11.7--pl5.22.0_2.simg

If you are missing any of these files, you should re run appropriate  online setup command, as per instructions in the Online Setup: 
> python download_offline_files.py --workflow test_files  
>  
> python download_offline_files.py --workflow read_filtering
>  
 
### Config File Creation   
The config file is the glue that holds this pipeline together. Below is an example config file for you to copy and paste and save as a .json file in the _workflow/config/_ directory.  
Copy and Paste the following config file and save as my_custom_readfiltering_config.json:  

{ 
   
    "files" : {  
        "SRR606249_subset10_1_reads.fq.gz",  
        "SRR606249_subset10_2_reads.fq.gz"  
    },  
  
    "workflows" : {  
        "read_filtering_pretrim_workflow" : {  
            "sample"    : ["SRR606249_subset10"],  
        },  
        "read_filtering_posttrim_workflow" : {  
            "sample"    : ["SRR606249_subset10"],  
            "qual"    : ["2","30"]  
        },  
    },  
  
    "read_filtering" : {  
        "read_patterns" : {  
            "pre_trimming_pattern"  : "{sample}_{direction}_reads.fq.gz",  
            "post_trimming_pattern" : "{sample}_{direction}.trim{qual}.fq.gz",  
        },  ``
        "direction_labels" : {  
            "forward" : "1",  
            "reverse" : "2"  
        },  
        "quality_assessment" : {  
            "fastqc_suffix": "fastqc",  
        },  
        "quality_trimming" : {  
            "trim_suffix" : "se"  
        },  
        "interleaving" : {  
            "interleave_suffix" : "pe"  
        },  
        "adapter_file" : {  
            "name" : "TruSeq2-PE.fa",  
        }  
    }  
}  
  
  
**Config File Disclaimer:** Other input files have not yet been tested with this workflow. If you wish to execute this workflow with alternative input files you must properly indicate the changes in this config file. These specifications include:  
* The paired end reads must follow the indicated nomenclature: {sample}_{direction}.fq.gz. Specifically, the two directions must be indicated with "_1_reads.fq" for the forward reads and "_2_reads.fq" for the reverse reads.  
* You must also make sure you change the specification for the sample id under both the read_filtering_pretrim_workflow and read_filtering_posttrim_workflow.  
* If you change the input files, you need to make sure you also have the correct adapter file (indicated on last line of the .json) associated with you samples.  
* If you wish to run this workflow with alternative quality trimming, this must be indicated under read_filtering_posttrim_workflow. The qualities to assessed in this example are 2 and 30. These values represent the lower and higher thresholds of quality tripping, with 2 being conservative and 30 being aggressive.  
  
## Workflow Execution
After you have created you config file, return to the _workflow/_ directory. Before executing singularity through snakemake, you must first specify the singularity bindpath as such:  
> $ export SINGULARITY_BINDPATH="data:/tmp"  
>  
Execution of the entire read filtering workflow can then be performed with: 
> $snakemake -p --use-singularity --configfile=config/my_custom_readfiltering_config.json {rules} {other options}
>  

The available rules to execute in the workflow are listed under "workflows" in your config file. For read filtering there are two rules that can be run independently, or together by listing them back to back in the command as such:  
> $ snakemake -p --use-singularity --configfile=config/my_custom_readfiltering_config.json read_filtering_pretrim_workflow read_filtering_posttrim_workflow  
>  

Additional options for snakemake can be found in the snakemake documentation https://snakemake.readthedocs.io/en/stable/executable.html (for a quicker run time it is recommended that you include the _--cores_ flag followed by an integer (e.g. 16) to specify the number of cores you wish to run). 

## Output
After successful execution of the read filtering workflow, you will find all of your outputs in the _workflow/data/_ directory. You should expect to see the following files for each sample (and read direction):  
* {sample}_{read)}_fastqc.html  
* {sample}_{read)}_fastqc.zip  
* {sample}_{read)}.trim{quality, 2 and or 30}_fastqc.html  
* {sample}_{read)}.trim{quality, 2 and or 30}_fastqc.zip  
* {sample}_{read)}.trim{quality, 2 and or 30}_se  
  
After you have reviewed these files, make sure they stay in the _workflow/data/_ directory. You are now ready to proceed to the **Assembly** workflow page.  

