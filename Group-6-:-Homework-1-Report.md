**SUMEGHA GODARA:**

**1) **
I deployed the CWL, Snakemake and Nextflow images on the instance "CyberCarpentry_2019". I cloned the github repository provided in the book chapter and created Docker file for 3 of the workflows. 
`git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter.git`

* A)
I encountered the error "gcc directory not found". I tried updating python version but did not work. Finally I pulled the CWL image from nvk747/cwl_docker2 and created the container. I then transferred the data and CWL files from my home directory to the container. I ran the workflow using the command  

* B) SnakeMake:
I installed snakemake from conda. 

* C) NextFlow:
`nextflow run /nf/work.nf --ctl_file /data1/paml0-3.ctl`

* D) GWL:

* Reprudicibility requires keen attention to the errors in code or files. 
* At this level more instructions would be helpful at least for me. I get confuse with the order of steps.
* Now after this homework I am a little comfortable building images, containers, data attachment to the containers, running workflows. 
**3)**
* Amazon AWS: cost to store 100 GB in S3(standard) = $2.30 per month
* Microsoft Azure: cost to store 100 GB in (Archive) = $0.10 per month
  Storage plan (Cool): $1.00 per month
* Google cloud platform: cost to store 100 GB in Multi regional storage = $2.60 per month