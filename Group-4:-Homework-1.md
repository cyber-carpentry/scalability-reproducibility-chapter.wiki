# Homework 1
-----------

## 1. Prepare working environment and run examples.

Clone the Github repository and build the container.

 	$ git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git
  	cd scalability-reproducibility-chapter
  	cd Docker
  	docker build -t scalability .
 
For Snakemake:

    docker run -t -v ${HOME}/scalability-reproducibility-chapter:/analysis evolutionarygenomics/scalability_snakemake snakemake -j 2 --timestamp -s /analysis/Snakemake/Snakefile -d /analysis/scalability-reproducibility-chapter

For CWL:

    docker pull nvk747/cwl_docker2
    docker run -it -v ${HOME}/scalability-reproducibility-chapter/data/:/data -v ${HOME}/scalability-reproducibility-chapter/CWL/:/cwl nvk747/cwl_docker2:latest
    cwl-runner /cwl/workflow_simple.cwl /cwl/workflow_simple-job.yaml

## 2. Compare syntaxes.

Snakemake's syntax is grouped by rules with an input and output for each rule.

CWL describes requirements, all of the inputs, all of the outputs, and then the workflow steps.

## 3. Cost

Storage of 100GB on Amazon S3 Standard = $2.30/month

Storage of 100GB on Google Cloud Storage = $2.60/month

## 4. Difficulties

* The first problem was at the moment to pull the images for Snakemaker. It was because DockerHub has as latest version this image evolutionarygenomics/scalability, instead evolutionarygenomics/scalability_snakemake.

* The other problem was setting up the different parameters needed for the command **docker run [OPTIONS] IMAGE [COMMAND] [ARG...]**.

* The paper was not clear about the images, and confuse us thinking that evolutionarygenomics/scalability images will works for CWL but is not. So, in order to run the appropriate image Vijey help us shearing with us her images nvk747/cwl_docker2. After that some configuration about the data folder was required, this command help us for the configuration.  

***

 `docker run -it -v /home/carlos88/scalability-reproducibility-chapter/data/:/data -v /home/carlos88/scalability-reproducibility-chapter/CWL/:/cwl nvk747/cwl_docker2:latest`

***

   