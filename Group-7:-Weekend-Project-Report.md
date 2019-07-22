# Weekend Project Report by Group 7

## Group members
- Chen 👩‍🎓
- Jayadev 👨‍🎓
- An 👨‍🎓

## 1. Overview of the project

**Project goals**
- [x] Learn how to contruct generalized, scalable and reproducible workflows (Explore multiple workflow management systems)
- [x] Learn how to use Makeflow and workqueue to scale a given workflow beyond a single node

**Project deliverables**
- [x] Using one of the packaging or container systems described (e.g., Conda, Guix, or Docker), prepare a working environment to run the examples. Now try to run the workflows using the tools presented and appreciate the different approaches to execute the same example.
- [x] Compare the different syntaxes used by the tools to define a workflow and explore how each tool describes the processes and the dependencies in a different way.
- [x] Use the Amazon EC2 calculation sheet, and calculate how much it would cost to store 100 GB in S3, and execute a calculation on 100 “large” nodes, each reading 20 GB of data. Do the same for another cloud provider.

**Project report format**
- Deliverables should consist of a report on Github (one report per team). Post the link to your report at the bottom of this HackMD.

## 2. Materials
- Strozzi et al. 2019 paper: https://link.springer.com/protocol/10.1007%2F978-1-4939-9074-0_24
- Strozzi et al. 2019 GitHub repository: https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter
- Strozzi et al. 2019 DockerHub repository: https://hub.docker.com/u/evolutionarygenomics/

## 3. Task-1: Run snakemake on single node
### 3.1 Approach-1: build docker image using dockerfile
#### 3.1.1 findings
- The Dockerfile is out of date, need to make some minor changes to build docker image
- The out-of-date Dockerfile may reduce reproducibility, a better approach is pull pre-build docker image from DockerHub
- However, Dockerfile is important. Because it shows what is happening under the hood. And users can edit the file for their task.

#### 3.1.2 work log
- [x] create a VM on Jetstream using the image "CyberCarpentry_2019" 
- [x] create a volume and attach to the VM
- [x] clone the GitHub repository to the volume 
```
git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter
```
- [x] build image using Dockerfile.snakemake
```
docker build -t snakemake-image -f Dockerfile.snakemake .
```
AND IT FAILED, below is the error message:
```
InvalidArchiveError('Error with archive /usr/local/pkgs/libgfortran-ng-7.3.0-hdf63c60_0.conda.  You probably need to delete and re-download or re-create this file.  Message from libarchive was:\n\nCan\'t initialize filter; unable to run program "zstd -d -qq" (errno=22, retcode=-30, archive_p=94069319569600)')
```
Problem should be in the Dockerfile.snakemake file
```
FROM conda/miniconda3
RUN conda config --add channels conda-forge
RUN conda install -y perl=5.22.0
RUN conda install -y -c bioconda paml=4.9 clustalo=1.2.4 wget=1.19.1
ADD pal2nal.pl /usr/local/bin/pal2nal.pl
RUN chmod +x /usr/local/bin/pal2nal.pl 

# For Snakemake
RUN conda install -y -c bioconda snakemake=4.2.0

```
We tried to fix it, see below
```
FROM conda/miniconda3
RUN conda config --add channels conda-forge
RUN conda install -y perl=5.22.0
RUN conda install -y -c bioconda paml=4.9 clustalo=1.2.4 wget=1.19.1
ADD pal2nal.pl /usr/local/bin/pal2nal.pl
RUN chmod +x /usr/local/bin/pal2nal.pl 

# For Snakemake
# RUN conda install -y -c bioconda snakemake=4.2.0 # THIS LINE IS WRONG
RUN pip install snakemake==4.2.0
```

### 3.2 Approach-2: pull a pre-built image from DockerHub
#### 3.2.1 findings
- Pull a pre-built image is straightforward and make like easier.
- For our own research, we definitely want to publish container on DockerHub.
- A GitHub repository links should be provided on the DockerHub page. The repository should have Dockerfile and app script and data

#### 3.2.2 work log
- [x] go to the DockerHub repository, and pull the image
```
docker pull evolutionarygenomics/scalability_snakemake
```
- [x] check if the image has been built
```
docker images
```
- [x] run the image using `docker run` command.
```
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```
docker run document: https://docs.docker.com/engine/reference/commandline/run/ or `docker run --help`
snakemake command document: https://snakemake.readthedocs.io/en/stable/executable.html

## 4. Task-2: Run CWL, GWL, Nextflow on single node
- jayadev joshi [1:41 AM]
Hey if anyone is feeling trouble in installing guix I found very useful script "https://git.savannah.gnu.org/cgit/guix.git/plain/etc/guix-install.sh" run as root, Once installed, Guix can be updated by running "guix pull". Run  "guix install gwl " to install gwl tool for workflow (edited) 

## 5. Task-3: Run snakemake on multiple nodes
This has to do with the Snakefile
```
TARGETS = list(map(lambda n: "../data/cluster%05d/results0-3.txt" % n, range(1, 73)))

rule all:
  input:
    expand("{cwd}/{target}", cwd=os.getcwd(), target=TARGETS)

rule clustal:
  input:
    "{cluster}/aa.fa"
  output:
    guidetree = "{cluster}/aa.ph",
    align = "{cluster}/aa.aln"
  shell:
    "clustalo -i {input} --guidetree-out={output.guidetree} > {output.align}"

rule pal2nal:
  input:
    "{cluster}/aa.aln"
  output:
    "{cluster}/alignment.phy"
  shell:
    "pal2nal.pl -output paml {input} {wildcards.cluster}/nt.fa > {output}"

rule codeml:
  input: "{cluster}/alignment.phy"
  output: "{cluster}/results0-3.txt"
  shell:
    "cd {wildcards.cluster}; echo | codeml ../paml0-3.ctl"

```

Snakefile syntax from https://snakemake.readthedocs.io/en/stable/snakefiles/writing_snakefiles.html
```
snakemake  = statement | rule | include | workdir
rule       = "rule" (identifier | "") ":" ruleparams
include    = "include:" stringliteral
workdir    = "workdir:" stringliteral
ni         = NEWLINE INDENT
ruleparams = [ni input] [ni output] [ni params] [ni message] [ni threads] [ni (run | shell)] NEWLINE snakemake
input      = "input" ":" parameter_list
output     = "output" ":" parameter_list
params     = "params" ":" parameter_list
log        = "log" ":" parameter_list
benchmark  = "benchmark" ":" statement
message    = "message" ":" stringliteral
threads    = "threads" ":" integer
resources  = "resources" ":" parameter_list
version    = "version" ":" statement
run        = "run" ":" ni statement
shell      = "shell" ":" stringliteral
```



## Questions & Answers
- Where (embarrassing) parallel is happening?


