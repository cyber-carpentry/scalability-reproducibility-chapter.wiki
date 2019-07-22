# Akshay Yadav
Since the emphasis was on reproducibility, attempts were made to run all the workflows inside the containers provided at https://hub.docker.com/u/evolutionarygenomics

## Common Workflow Language (CWL)
* The CWL workflow docker was pulled from https://hub.docker.com/r/evolutionarygenomics/scalability_cwl

* Apparently, this docker does not install `nodejs` which is required for execution by the CWL workflow engine. Therefore, the docker file had to be edited to accomodate the installation of `nodejs`. Subsequently, a new docker image was built for executing the CWL workflow. Also, `pip` has some problems in installing the cwl worflow engine. Therefore `apt-get` was employed in the Dockerfile for installing the `cwltool`

* Next, the workflow is made up of 5 `cwl` scripts which are called sequentially while executing the workflow. The `workflow.cwl` calls the `per_cluster_workflow.cwl` which in-turn executes the entire workflow for each gene family cluster in the data directory. The `per_cluster_workflow.cwl` calls the `clustalo.cwl`, `codeml.cwl` and `pal2nal.cwl` files which execute the individual workflow steps. Changes had to be made to the `clustalo.cwl` and `codemal.cwl` scripts since docker images they are trying to pull from online docker registries are not available anymore. Specifically, the `dockerPull` command in the `clustalo.cwl` file was changed from `biocontainers/clustal-omega` to `biocontainers/clustal-omega:v1.2.1_cv5`. Similarly, the `dockerPull` command in the `codeml.cwl` was changes from `quay.io/biocontainers/paml` to `quay.io/biocontainers/paml:4.9--h14c3975_4`

* Finally, the workflow was executed through the `CWL` docker image by bind mounting the `data` directory and `CWL` files directory inside docker at `/` using the following command:
`docker run -v CWL/:/CWL -v data/:/data cwl CWL/workflow.cwl --clusters data`


## Snakemake
* The docker image for the snakemake workflow was pulled from from https://hub.docker.com/r/evolutionarygenomics/scalability_snakemake

* Subsequently, the workflow was executed through the docker using the following command:
`docker run -v Snakemake/:/Snakemake -v data/:/data -w /Snakemake evolutionarygenomics/scalability_snakemake snakemake -j 10`

* The `-v` flag mounts the data directory and the `Snakemake` directory containing the `snakefile` inside the docker at `/`. The `-w` flag sets the working directory as the`Snakemake` directory since we need to `cd` in to the directory to run the `snakefile` as instructed in the paper. The `-j` flag runs the workflow on multiple (10) cores.

## Nextflow
* The docker image containing all the programs was pulled from https://hub.docker.com/r/evolutionarygenomics/scalability

* This workflow engine directly takes the docker image as an argument for running the workflow. Java 8 is required by `nextflow`. The `nextflow` tool was installed using following commands:
`curl -s https://get.nextflow.io | bash`
The `nextflow` executable is downloaded into the working directory

* Subsequently, the workflow was executed using the `nextflow` engine with the docker container as an argument:
`./nextflow run Nextflow/workflow.nf -with-docker evolutionarygenomics/scalability`

The different workflow engines described in the paper have different modes of execution and different levels of complexity in workflow building and execution. The `nextflow` tool seems to be the easiest and most straightforward in  workflow execution. The workflow tool takes a docker image as a command-line argument containing all the tools required for execution of workflow. Since the `nextflow` executable is run from host system and not the container, the execution might run into problems on different systems. On the other hand, the `CWL` workflow tool can be installed and initiated from inside a container but might have  some installation problems. Also, the process of building or defining a workflow through `CWL` seem complicated as compared to `nextflow` and `snakemake`. Finally, the `snakemake` workflow tool can also be executed through a container with multiple cores. Defining/building a workflow in also seems to be easier in `snakemake` than `CWL` or `nextflow`


# SUMEGHA GODARA

### 1)

I deployed the CWL, Snakemake and Nextflow images on the instance "CyberCarpentry_2019". I cloned the github repository provided in the book chapter and created Docker file for 3 of the workflows. 
` git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git `
 

#### (A) CWL
I encountered the error "gcc directory not found". I tried updating python version but did not work. Finally I pulled the CWL image from nvk747/cwl_docker2 and created the container. I then transferred the data and CWL files from my home directory to the container using
 ` docker run -it -v /home/sgo012/hw1/data:/data /home/sgo012/hw1/cwl:/cwl sgo012/cwl `. I ran the workflow using the command ` cwl-runner workflow_simple.cwl workflow_simple-job.yaml `

#### (B) SnakeMake:
I installed snakemake from lower version of conda. Changes made in Dockerfile as follows:

`FROM conda/miniconda3`
`RUN conda config --add channels conda-forge`
`RUN conda install -y perl=5.22.0`
`RUN conda install -y -c bioconda paml=4.9 clustalo=1.2.4 wget=1.19.1`
`ADD pal2nal.pl /usr/local/bin/pal2nal.pl`
`RUN chmod +x /usr/local/bin/pal2nal.pl`
`# For Snakemake`
`RUN conda install -y -c bioconda snakemake=3.11.2`
`ADD Snakefile Snakefile`

Ran the snakemake using following command: 
`snakemake --cores 4` 

#### (C) NextFlow: Ran the nextflow using the following command
`nextflow run /nf/work.nf --ctl_file /data1/paml0-3.ctl`

#### (D) GWL: Could not figure this out.

* Reprudicibility requires keen attention to the errors in code or files. It is sometimes easier to build a code by yourself than reproduce from someone else's work as it takes hours to find one tiny mistake somewhere. 
* At this level more instructions would be helpful at least for me. I get confuse with the order of steps. 
**What we would do differently** I would provide the step by step instructions. It can be more neat.
* Now after this homework I am a little comfortable building images, containers, data attachment to the containers, running workflows. 
**Surprising** thing was the time taken for processing such a huge data using workflow managers.

### 2) 
Snakemake and nextflow were easier than the CWL and GWL. I could not figure out GWL. 

### 3)

* Amazon AWS: cost to store 100 GB in S3(standard) = $2.30 per month
* Microsoft Azure: cost to store 100 GB in (Archive) = $0.10 per month
  Storage plan (Cool): $1.00 per month
* Google cloud platform: cost to store 100 GB in Multi regional storage = $2.60 per month


***

# Yafang Guo
##  (1) CWL (run outside a container)
* install cwl-runner

     `virtualenv -p python2 venv   # Create a virtual environment, can use python3 as well`
     
      `source venv/bin/activate     # Activate environment before installing cwltool`
     
      `pip install cwlref-runner`

* run 
     `CWL/workflow.cwl --clusters data`
* errors encountered
     1) "Docker is not available for this tool, try --no-container to disable Docker" 
         
        solution: revise the .cwl file where DockerRequirement: DockerPull by adding the correct tag
     2) "cwl-runner command not found"
         
        solution: set up a virtual environment (listed earlier)

## (2) Nextflow (the easiest one, took 2 hours and 40 minutes)
* install Nextflow
    
      `curl -s https://get.nextflow.io | bash`
* run Nextflow
    
      `./nextflow run Nextflow/workflow.nf -with-docker evolutionarygenomics/scalability`

## (3) Snakemake (run inside a container)
* install conda and snakemake
     
      `conda install -c bioconda snakemake `
* run 
     
     `cd Snakemake`
     `snakemake`

