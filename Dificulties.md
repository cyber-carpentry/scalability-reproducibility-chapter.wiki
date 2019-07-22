* The first problem was at the moment to pull the images for Snakemaker. It was because DockerHub has as latest version this image evolutionarygenomics/scalability, instead evolutionarygenomics/scalability_snakemake.

* The other problem was setting up the different parameters needed for the command **docker run [OPTIONS] IMAGE [COMMAND] [ARG...]**.

* The paper was not clear about the images, and confuse us thinking that evolutionarygenomics/scalability images will works for CWL but is not. So, in order to run the appropriate image Vijey help us shearing with us her images nvk747/cwl_docker2. After that some configuration about the data folder was required, this command help us for the configuration.  

***

 `docker run -it -v /home/carlos88/scalability-reproducibility-chapter/data/:/data -v /home/carlos88/scalability-reproducibility-chapter/CWL/:/cwl nvk747/cwl_docker2:latest`

***

   