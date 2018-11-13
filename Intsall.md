#Install
 
The metagenomics workflows require the following software to be installed:
* Singularity (or Docker)
* Python 3
* Conda
* Snakemake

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

