**SUMEGHA GODARA:**


I deployed the CWL, Snakemake and Nextflow images on the instance "CyberCarpentry_2019". I cloned the github repository provided in the book chapter and created Docker file for 3 of the workflows. 

**A) CWL:**
I encountered the error "gcc directory not found". I tried updating python version but did not work. Finally I pulled the CWL image from nvk747/cwl_docker2 and created the container. I then transferred the data and CWL files from my home directory to the container. I ran the workflow using the command  

**B) SnakeMake:**
I installed snakemake from conda. 

**C) NextFlow:**
`nextflow run /nf/work.nf --ctl_file /data1/paml0-3.ctl`

**D) GWL:**

* Reprudicibility requires keen attention to the errors in code or files. 
* At this level more instructions would be helpful at least for me. I get confuse with the order of steps.
* Now after this homework I am a little comfortable building images, containers, data attachment to containers. 
