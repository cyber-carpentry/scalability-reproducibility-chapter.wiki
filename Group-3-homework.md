# Group 3 Weekend Homework

## Question 1
#### Using one of the packaging or container systems described (e.g., Conda, Guix, or Docker), prepare a working environment to run the examples. Now try to run the workflows using the tools presented and appreciate the different approaches to execute the same example.

Conda/Snakemake: Run by Amy (didn't finish running)
    Extra instructions not in chapter:\
    1. Enter container install snakemake and git\

Conda/CWL: Run by Jiannan
    In CWL, follow the instruction but change three places in the original files.\
    1. CWL/workflow.cwl --biocontainers/clustal-omega:v1.2.1_cv5\
    2. CWL/pal2nal.cwl --imageID--dockerPull, add the image name and tag\
    3. CWL/codeml.cwl --update the image tag\


## Question 2
#### Compare the different syntaxes used by the tools to define a workflow and explore how each tool describes the processes and the dependencies in a different way.

Summary: Each workflow program has a similar structure - they define inputs, directions for processing inputs, and outputs. They vary in how many other dependencies and information they need (at least for this example). 

The Snakemake workflow consists of a series of rules. Each rule has an input, output, and a set of functions to perform on the input in order to produce the output (shell). The first rule (rule all) defines the target (results, in this example, the dN/dS results).

The Guix Workflow Language (GWL) consists of a series of processes. In the example, each process is named, the analysis program is called (Clustal Omega, pal2nal, and CodeML), and then a procedure is defined, which includes inputs and outputs. The example includes applies the three processes separately to each cluster

The Common Workflow Language (CWL) begins by defining all of the inputs and outputs in the "per_cluster_workflow" document. It then includes a series of steps that define in, out, and what to run. Each analysis program has its own file for "run", which includes inputs, outputs, functions, and arguments. The "workflow" document calls the "per_cluster_workflow", directing it to the appropriate folders and pre-processing the data.

The Nextflow workflow consists of a set of processes. Each process has an input, output, and a set of functions to perform on the input in order to produce the output (script). It begins by defining files and directories.

## Question 3
#### Use the Amazon EC2 calculation sheet, and calculate how much it would cost to store 100 GB in S3, and execute a calculation on 100 “large” nodes, each reading 20 GB of data. Do the same for another cloud provider.


https://calculator.s3.amazonaws.com/index.html
![](https://i.imgur.com/SdCWsE7.png)

![](https://i.imgur.com/zMdgmJy.png)

## Question 4
#### Also mention what you’ve learned in this exercise, what was particularly surprising, and how you might do things differently if you were the authors of that chapter.

The authors were not consistent with how much information they gave to reproduce the workflow examples. They provided Docker containers for Snakemake and CWL using Conda, but they did not do the same for the other combinations of packaging systems and workflow programs. The authors didn't provide very detailed instructures for how to work with docker or github - I had to refer to course notes for that. It helped me practice working with github repositories through a docker container, though.

For the CWL workflow, the workflow cannot run by default, the main problem is that the docker image used by the author is not auto updated and the author did not specify the version in their code, which takes a lot of time to fix. So when we made our own workflow and containers, it is important to make the image auto-updated.