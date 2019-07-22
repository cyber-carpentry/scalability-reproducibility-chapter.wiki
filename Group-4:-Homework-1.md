# Homework 1
-----------

We started an instance on Jetstream based on Ubuntu 18.04 Devel and Docker v1.22.

## 1. Prepare working environment and run examples.

Clone the Github repository and build the container.

 	git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git
  	cd scalability-reproducibility-chapter
  	cd Docker
  	docker build -t scalability .
 
For Snakemake:

    docker run -t -v ${HOME}/scalability-reproducibility-chapter:/analysis evolutionarygenomics/scalability_snakemake snakemake -j 2 --timestamp -s /analysis/Snakemake/Snakefile -d /analysis/scalability-reproducibility-chapter

For CWL:

    docker pull nvk747/cwl_docker2
    docker run -it -v ${HOME}/scalability-reproducibility-chapter/data/:/data -v ${HOME}/scalability-reproducibility-chapter/CWL/:/cwl nvk747/cwl_docker2:latest
    cwl-runner /cwl/workflow_simple.cwl /cwl/workflow_simple-job.yaml

If you try to stop the Snakemake workflow using Ctrl + C, Snakemake will continue to run on the container while returning you to outside the container.  In order to start another Snakemake workflow, you must first run
 
    cd ~
    cd scalability-reproducibility-chapter
    sudo rm -rf scalability-reproducibility-chapter

to stop your previous Snakemake workflow from running.

Then re-run

    docker run -t -v ${HOME}/scalability-reproducibility-chapter:/analysis evolutionarygenomics/scalability_snakemake snakemake -j 2 --timestamp -s /analysis/Snakemake/Snakefile -d /analysis/scalability-reproducibility-chapter

## 2. Compare syntaxes.

Snakemake's syntax is grouped by rules with an input and output for each rule.

CWL describes requirements, all of the inputs, all of the outputs, and then the workflow steps.

## 3. Cost

Storage of 100GB on Amazon S3 Standard = $2.30/month

Storage of 100GB on Google Cloud Storage = $2.60/month

Compute cost on Google Cloud: $0.031611 per core hour => $3.1611 per hour for our problem
Compute cost on Amazon: a "large" instance is 2 vCPUs at $0.10/hour => $5.00 per hour for our problem

## 4. Difficulties

* The first problem was in pulling the images for Snakemake. It was because DockerHub has as the latest version this image:

      evolutionarygenomics/scalability

    instead of this image:

      evolutionarygenomics/scalability_snakemake.

* The other problem was setting up the different parameters needed for the command 
     
      docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

* The paper was not clear about the images and confused us into thinking that evolutionarygenomics/scalability images would work for CWL, which is not true.  So, in order to run the appropriate image, Vijay helped us by sharing with us the images 

      nvk747/cwl_docker2. 

     After that, some configuration for the data folder was required.  This command helped us run the configuration:

      docker run -it -v ${HOME}/scalability-reproducibility-chapter/data/:/data -v ${HOME}/scalability-reproducibility-chapter/CWL/:/cwl nvk747/cwl_docker2:latest`
   
## Acknowledgments

Thank you, Vijay, for sharing your image with us!