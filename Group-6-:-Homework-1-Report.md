## Report by Vijay Nagampalli
The purpose of this exercise to learn to create docker containers and implementing reproducibility in our work. This work was done as a part of cyber-carpentry 2019 workshop. This project executes the same analysis using a number of workflow systems and how these follow different approaches to tackle execution and reproducibility issues. 

All the data and instructions were provided from Strozzi F. et al. (2019) Scalable Workflows and Reproducible Data Analysis for Genomics. In: Anisimova M. (eds) Evolutionary Genomics. Methods in Molecular Biology, vol 1910. Humana, New York, NY and linked to https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git. 

**Action plan:**
create and deploy docker containers to run different workflows.

**Step1:**
I had created an instance in my Jetstream account named: Docker-Singularity-conda. The base image of this instance is Ubuntu 18_04 and is preinstalled with Docker, conda, and makeflow.

**Step2:**
docker images were built on my machine individually using the following command: docker build -t nvk747/docker-image-name . with the Dockerfile and pal2nal2.pl file in a folder. The generated docker images were pushed to docker hub using docker push nvk747/image-name: latest. 
The same files were kept on Github and automated building of docker containers was tested parallelly.  

**Step3:** 
All docker images are pulled on jetstream instance for testing and running. 
docker pull nvk747/docker-image-name.

**Step4:** 
The docker containers were generated along with script-data (/data folder) and other files were bind-volumed using the following command. 
docker run -it -v {path to data folder}:/data -v {path to other required files}:/files nvk747/docker-image. 

In and out the docker containers was executed using ctrl p + q and docker attach container-name.
Execution of Snakemake workflow. 

Dockerimage was build from Dockerfile with following modifications:
## Execution of Snakemake pal2nal.pl pipeline 
RUN conda install -y -c bioconda snakemake=3.11.2 | lower conda version was specified as snakemake=4.2.0 had given me problem during docker building. higher versions of snakemake were unable to generate docker-images. This is likely due to compatiblity of miniconda build with snakemake version. 
ADD Snakefile Snakefile | the snakefile was added to the docker container. 
The snakemake workflow was sucessfully executed using the command:
**snakemake --cores 4 -s Snakefile**

## Execution of CWL pal2nal.pl pipeline 
Dockerimage was build from Dockerfile with following modifications: During the build the following error was generated : _**raise VersionConflict(dist, req).with_context(dependent_req)**_
_**pkg_resources.ContextualVersionConflict: (avro 1.8.2 (/usr/local/lib/python2.7/site-packages), Requirement.parse('avro==1.8.1'), set(['schema-salad**_

Tried various alternative solutions to correct the version of Avro in the docker built. finally used the following commands:

### Install the CWL reference engine
RUN apt-get -y update
RUN apt-get -y install cwltool
RUN apt-get -y install curl
RUN curl -sL http://deb.nodesource.com/setup_10.x |bash -
RUN apt-get -y install nodejs

The CWL was executed using the following command:
**cwl-runner workflow_simple.cwl workflow_simple-job.yaml**

## Execution of Nextflow pal2nal.pl pipeline
Docker image was created using Dockerfile and pal2nal.pl

FROM conda/miniconda3
RUN conda config --add channels conda-forge
RUN conda install -y perl=5.22.0
RUN conda install -y -c bioconda paml=4.9 clustalo=1.2.4 wget=1.19.1
ADD pal2nal.pl /usr/local/bin/pal2nal.pl
RUN chmod +x /usr/local/bin/pal2nal.pl
install nextflow reference engine
RUN conda install -c bioconda nextflow=19.04.1

## **Things learned during this exercise:**

1. This short project helped in understanding the concept of scalability from single to the multistaged running of files. Running many files in a simple and reproducible manner using Docker/Singularity/program management. 
  
2. Package Versions needs to be checked and an update should be done.
3. Specify the Version explicitly in each docker-file for all packages.
4. 
**1) ** I deployed the CWL, Snakemake and Nextflow images on the instance "CyberCarpentry_2019". I cloned the github repository provided in the book chapter and created Docker file for 3 of the workflows. git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git
•	A) I encountered the error "gcc directory not found". I tried updating python version but did not work. Finally I pulled the CWL image from nvk747/cwl_docker2 and created the container. I then transferred the data and CWL files from my home directory to the container. I ran the workflow using the command
•	B) SnakeMake: I installed snakemake from conda.
•	C) NextFlow: nextflow run /nf/work.nf --ctl_file /data1/paml0-3.ctl
•	D) GWL:
•	Reprudicibility requires keen attention to the errors in code or files.
•	At this level more instructions would be helpful at least for me. I get confuse with the order of steps.
•	Now after this homework I am a little comfortable building images, containers, data attachment to the containers, running workflows. 3)
•	Amazon AWS: cost to store 100 GB in S3(standard) = $2.30 per month
•	Microsoft Azure: cost to store 100 GB in (Archive) = $0.10 per month Storage plan (Cool): $1.00 per month
•	Google cloud platform: cost to store 100 GB in Multi regional storage = $2.60 per month
