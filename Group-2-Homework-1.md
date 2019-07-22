1. Working environments to run example workflows

   _Snakemake_
   ```shell
   git clone https://github.com/EvolutionaryGenomics/scalability-reproducibility-chapter
   docker pull evolutionarygenomics/scalability_snakemake
   docker run -v /Users/stephanieprince/scalability-reproducibility-chapter/:/repo -it      evolutionarygenomics/scalability_snakemake sh
   cd repo
   cd Snakemake
   snakemake
   ```


   _CWL_

2. Compare the different syntaxes used by the tools to define a workflow and explore how each tool describes the processes and the dependencies in a different way.


3. Use the Amazon EC2 calculation sheet, and calculate how much it would cost to store 100 GB in S3, and execute a calculation on 100 “large” nodes, each reading 20 GB of data. Do the same for another cloud provider.

It depends on how you're the reading and treating the data in your process. In Amazon EC2, for an extra large a1.4xlarge server, which reads all 20 GB at once, it's $1265/hr for 1 hr/day for one month. If you're able to use less RAM and use an a1.large server $159 dollars/hr for one month.  S3 storage is $2.30/month. 
In Microsoft Azure, 100GB storage is $2.08/month, the cost is $1500 for a 4 core 28GB of RAM for 30/hrs month.