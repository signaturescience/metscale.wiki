#Install
 
The metagenomics workflows require the following software to be installed:
* Singularity (or Docker)
* Python 3
* Conda
* Snakemake
* OSF client

The following instructions will help you get started installing and running the software above.

## Singularity 
There are two versions that you can install for singularity. The latest version is 2.5.1, but the more widely available version 2.4.6. To install your version of choice simply execute the following commands (below we are installing version 2.4.6, but you can replace this with the newest version if you wish):

> $wget 
https://github.com/singularityware/singularity/releases/download/2.4.6/singularity-2.4.6.tar.gz  
>
> $tar xvf singularity-2.4.6.tar.gz 
> 
> $cd singularity-2.4.6  
>
> $./configure --prefix=/usr/local  
>
> $make  
>
> $sudo make install  
>

To check that singularity is in stalled check the version by running this command: 

> singularity --version  

## Python 3
To install python with Aptitude:

> $sudo apt-get -y update
>
> $sudo apt-get -y install python-pip python-dev
>

## Conda
Once Python is installed, you can install the latest version of Miniconda using the following commands: 

> $wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh  
>
To check that you have installed conda and which version, use:
> $which conda  
>
> $conda --version  
>
> $python --version  
>

Now you need to add the required conda channels:
> $conda update  
>  
> $conda config --add channels r  
>  
> $conda config --add channels defaults  
>  
> $conda config --add channels conda-forge  
>  
> $conda config --add channels bioconda  
>  

## Create Conda Environment 
Now that you have conda installed, you can create an environment for your metagenomics work called _metag _: 
> $ conda create --name metag
>  

You can activate and deactivate this environment by the following commands. The can be executed from any directory. It is important to make sure that you have activated the _metag_ environment every time you start a new session in this metagenomics workflow. For now practice turning it on and off, but make sure you re-activate the metag environmnet before you proceed with this documentation: 

To activate: 
> $soure activate metag  
>
  
To de-activate:  
> $source deactivate metag  
>  

## Snakemake
To install snakemake, use the following command: 
> $pip install snakemake  
>  

## Open Science Framework
The final installation is the Open Science Framework CLI client:
> $pip install --user osfclient  
>  

Now that you have completed all of the installs, you are not ready to proceed to the **Online Setup**  
