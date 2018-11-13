# Read Filtering

## Workflow Overview 

### Before You Begin:
This workflow performs read filtering, adapter trimming, and quality assessment of paired end Illumina reads. This workflow has been tested to run offline in an air-gapped system. To successfully replicate this, it is assumed that you first ran through the Installation and Online Setup pages of this documentation. You should now have your _metag_ environment activated. If you ran the Online setup with the _test_files_ and read_filtering_ flags, then you should have the following items in your directories: 

In the _workflow/_ directory:  
* SRR606249_subset10_2_reads.fq.gz (forward reads, downloaded with the _test_files_ flag)  
* SRR606249_subset10_2_reads.fq.gz (reverse reads, downloaded with the _test_files_ flag)  
* TruSeq2-PE.fa (adapter file, downloaded with the _read_filtering_ flag)  

In the _container_images/_ directory you should see the following singularity images that were created from the downloaded bio-containers when running the _read_filtering_ flag:  
* trimmomatic-0.36--5.simg
* fastqc-0.11.7--pl5.22.0_2.simg

It is important to make sure that prior to running the Read Filtering workflow you have successfully followed the Offline setup. To run the provided test files you must run both of the following commands from the _workflow/_ directory:  

> python download_offline_files.py --workflow test_files  

This will download the Illumina paired end files and save them to the _workflow/data/_ directory  

> python download_offline_files.py --workflow read_filtering  

This will download the adapter file for the paired and reads and save them to the _workflow/data/_ directory. It will also download the biocontainer(s) to run Read filtering analyses, create a singularity image, and store it in the _container_images/_ directory.  
 
### Config file and Inputs  
The config file is the glue that holds this pipeline together. Below is an example config file for you to copy and paste and save as a .json file (for example: _my_custom_readfiltering_config.json_). This example .json below is using the the input files "_SRR606249_subset10_1_reads.fq.gz_" and "_SRR606249_subset10_2_reads.fq.gz_". If you wish to change the input files you must indicate the changes in a few locations in this config file. First, it is important to make sure that the nomenclature of the paired end reads follow {sample}_{direction}.fq.gz. Specifically the two directions must be indicated with "_1_reads.fq" for the forward reads and "_2_reads.fq" for the reverse reads. You must also make sure you change the specification for the sample id under both the read_filtering_pretrim_workflow and read_filtering_posttrim_workflow. Second, if you change the input files, you need to make sure you also have the correct adapter file (indicated on last line of the .json) associated with you samples. Lastly, if you wish to run this workflow with alternative quality trimming this is indicated under read_filtering_posttrim_workflow. The qualities to assessed in this example are 2 and 30. These values represent the lower and higher thresholds of quality tripping, with 2 being conservative and 30 being aggressive. 

### Copy and Paste the following config file and save as my_custom_readfiltering_config.json:
>{
    <p>"files" : {  
        <p>"SRR606249_subset10_1_reads.fq.gz",  
        <p>"SRR606249_subset10_2_reads.fq.gz"  
>    },  
>  
>    "workflows" : {  
>        "read_filtering_pretrim_workflow" : {  
>            "sample"    : ["SRR606249_subset10"],  
>        },  
>        "read_filtering_posttrim_workflow" : {  
>            "sample"    : ["SRR606249_subset10"],  
>            "qual"    : ["2","30"]  
>        },  
>    },  
>  
>    "read_filtering" : {  
>        "read_patterns" : {  
>            "pre_trimming_pattern"  : "{sample}_{direction}_reads.fq.gz",  
>            "post_trimming_pattern" : "{sample}_{direction}.trim{qual}.fq.gz",  
>        },  ``
>        "direction_labels" : {  
>            "forward" : "1",  
>            "reverse" : "2"  
>        },  
>        "quality_assessment" : {  
>            "fastqc_suffix": "fastqc",  
>        },  
>        "quality_trimming" : {  
>            "trim_suffix" : "se"  
>        },  
>        "interleaving" : {  
>            "interleave_suffix" : "pe"  
>        },  
>        "adapter_file" : {  
>            "name" : "TruSeq2-PE.fa",  
>        }  
>    }  
>}  
>  

## Execution
* rules to select 
* parameters
>Code here

## Output
* what to expect here


## This will also be the template for Assembly, Comparison, and Tax Classification 
