# Methods
These are the methods used for the research. The text below provides information about what these methods are and the scripts used in order to get results. It is important to note that, the scripts that will be referred to, there are in the folder scripts of this repository. The terminology used to describe the methods are taken by different sources from the internet.
***

1.**Reads Quality Control using FastQC**. > FastQC, provides a quality control that ensures that our raw data are good and ready to be analyzed. In order to use FastQC, the following command was used in the command line. 

* **command** : fastqc  *.fastq.gz -o rna_trimmed_results   rna_fastqc 

***

2.**Reads Preprocessing using Trimmomatic**. > Trimmomatic achieves a variety of useful trimming tasks for Illumina paired-end and single-ended data. In order to use Trimmomatic, the following command was used in the command line. 


* **command**: trimmomatic PE -threads 8 -phred33 SRR4342137.1.fastq.gz  SRR4342137.2.fastq.gz  
/home/marke/rnatrimmed/rna37  / LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

***

3.**DNA Assembly using Megahit**. > Megahit is a de novo assembler that is used to assemble large and complex metagenomics in a time and cost efficient way. The scripts used for this methods can be found at scripts/megahit1.sh and scripts/megahit2.sh

***

4.**Assembly Evaluation (Binning Evaluation) using MetaQuast.**.M> etaQUAST evaluates and compares metagenome assemblies based on alignments to close references. In order to use MetaQuast, the following command was used in the command line. 

* **command** : metaquast.py  ~/results/megahit_results1/final.contigs.fa  -1 ~/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz  -2 ~/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz  
  
***

5.**Binning Evaluation using CheckM.**>  CheckM provides a set of tools for assessing the quality of genomes recovered from isolates, single cells, or metagenomes. The script used can be found at scripts/checkM.sh


***

6.**Functional Annotation using Proka**.> Prokka is a software tool for the rapid annotation of prokaryotic genomes. The script used can be found at scripts/annotation.sh 



***

7.**Phylogenetic placement using Phylophlan.** > Phylophlan is a computational pipeline for reconstructing highly accurate and resolved phylogenetic trees based on whole-genome sequence information. The script used can be found at scripts/phylophlan.sh


***

8.**Mapping using BWA**.>  BWA is a software package for mapping low-divergent sequences against a large reference genome, such as the human genome. The script used can be found at scripts/bwa.sh


***

9.Reads counting using Htseq. Htseq is a python package that calculates how many reads map to different genes. The script can be found at scripts/htseq.sh