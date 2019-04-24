Methods
 Basic Analysis
*  Metagenome assembly
*  Binning
*  Quality check of assembly and bins
*  Functional annotation
*  Basic phylogenetic placement of bins (Taxonomic ID)
*  Reads preprocessing: trimming + quality check (before and after)
*  Analyses of activity (expression level) of different bins

***

** Details for Basic Analysis **

1.  Reads Quality Control- FastQC
FastQC: quality control checks to ensure that the raw data looks good  and there are no problems or biases in your data which may affect how you can usefully use it

**command** : fastqc  *.fastq.gz -o rna_trimmed_results   rna_fastqc 

***

2. Reads Preprocessing-Trimmomatic
Trimmomatic: `Trimmomatic performs a variety of useful trimming tasks for illumina paired-end and single ended data.`

**command** : trimmomatic PE -threads 8 -phred33 SRR4342137.1.fastq.gz  SRR4342137.2.fastq.gz  
/home/marke/rnatrimmed/rna37  / LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36


***

3.  DNA Assembly-Megahit 
MEgahit: `MEGAHIT is a NGS de novo assembler for assembling large and complex metagenomics data in a time- and cost-efficient manner`.
It requires time to run so I created a script, I sbatch it and waited to run for max 8h.
 The **script** is :
 #SBATCH -A g2019003
 #SBATCH  -p core
 #SBATCH -n 2
 #SBATCH  -t 7:00:00
 #SBATCH-J DNA_Assembly
 #SBATCH--mail-type=ALL
 #SBATCH--mail-user ****@gmail.com
 #Load modules 
 module load bioinfo-tools
 module load megahit 
 #Your commands
  megahit -1  ~/home/marke/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz  ~/home/marke/DNA_trimmed   /SRR4342129_2.paired.trimmed.fastq.gz  kmin-1pass  --k-max 105 --kstep 10  -o   ~/home/marke/megahit_results
 megahit -1   ~/home/marke/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz  ~/home/marke/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz  kmin-1pass  --k-max 105 --kstep 10     -o   ~/home/marke/megahit_results

***

4. Assembly Evaluation (Binning Evalution) - MetaQuast
**MetaQUAST  **: `MetaQUAST evaluates and compares metagenome assemblies based on alignments to close references.`
**command** : metaquast.py  ~/results/megahit_results1/final.contigs.fa  -1 ~/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz  -2 ~/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz  
  
5. Binning Evaluation - CheckM
> CheckM provides a set of tools for assessing the quality of genomes recovered from isolates, single cells, or metagenomes. It provides robust estimates of genome completeness and contamination by using collocated sets of genes that are ubiquitous and single-copy within a phylogenetic lineage.

checkm lineage_wf -t 8 -x fa   ~/Genome_Analysis/results/metabat/metabat2  ~/Genome_Analysis/results/checkM/checkM2




6. Functional Annotation - Proka 
Prokka : >  Prokka is a software tool for the rapid annotation of prokaryotic genomes
