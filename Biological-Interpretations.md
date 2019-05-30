
# Background
It is well known that some marine areas have low dissolved oxygen concentrations that are called dead zones. This phenomenon can have serious effects on the economy and ecology. For that reason, this paper examines samples from bacterioplakton taken by different environmental conditions. 
The results found that all groups have high active metabolism and they found also genes that are responsible for aerobic respiration. 
In our scientific approach,  we used samples from different environments, an oxic and a hypoxic one. Our dataset was quite smaller than the original, for that reason, different results may occur.   


# Preprocess 

In order to start our study, the data needed to be preprocessed using FastQc and Trimmomatic. 
### Reads Quality Control

It is known that it is not recommended to use raw data directly to analysis. That's because the quality might not be the best possible and that might lead to errors for the interpretation of the results. 
For that reason, to our experiment, we used FastQC tool. 
This tool, according to the lab manual, is the ideal one for our study. It performs a simple analysis,>  providing an output where the user can be informed if the data are well-structured. 
>   
> The  general structure of FastQC file is as follows: 
* > 	The first line starts  with  a '@' character and is followed by a sequence identifier and an optional description 
* > 	The second line is the raw sequence letters.
* > 	The third line begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
* > 	The fourth line encodes the quality values for the sequence in Line 2. It is mandatory to contain the same number of symbols as letters in the sequence.

 
> The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error, i.e. that the base is incorrect. If P is the error probability, then:
>   P = 10-Q/10
>   Q = -10 log10(P)
> Most of the times the Quality Scores are often represented as ASCII Characters.

* How is the quality of your data? 


* What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
 
The quality was low since the study is based on metagenomics and the samples were direct taken by the environment. It is important to have the optimal quality of our data. 

***


### Reads Preprocessing

-  How many reads have been discarded after trimming? 
After trimming the results were better for analysis. 

-  How can this affect your future analyses and results? 
An important step in our study, since we are working with short-reads, is removing the low-quality samples since they are not important to our research.
The tool used for our analysis is Trimmomatic. > Trimmomatic is a command tool where is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. These adapters can pose a real problem depending on the library preparation and downstream application.  

* How is the quality of your data after trimming? 




*  What do the LEADING, TRAILING and SLIDINGWINDOW options do? 
According to documentation: 

1.  SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below . threshold.
1. LEADING: Cut bases off the start of a read, if below a threshold quality	
1. TRAILING: Cut bases off the end of a read, if below a threshold quality


#  Metagenome Assembly 

There is multiple software for the metagenome assembly. In our research, we used Megahit. 
> Megahit is designed for large and complex metagenomics reads.
It is important to check if our assembly is good. In order to achieve that, we used Metaquast. 
Metaquast compares our assembly  to a reference genome.  
 
# Binning 
> Binning is the process of classifying those contigs into different organisms to reconstruct genomes. For this step, we used Metabat. This bioinformatics tool integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency. 
>  So as to verify if each bin is only by one genome, or to check if we have one genome per bin or if it is still a mix, we have to evaluate the bins. In order to achieve that, we used CheckM. > CheckM is a tool where it calculates the estimated completeness, contamination and it gives a taxonomic ID. 

#  Annotation 

 > Annotation is the process where it predicts what genetic elements can be encoded. For this process, we use Prokka. This tool predicts and identifies genetic elements encoded in the genome.  


# Phylogenetic Placement of Bins

Since our data were extracted directly from the environment, it is not clear with which organisms are we working with. For that reason, we have to construct the phylogenetic tree. >  Phylophan reconstructs highly accurate and resolved phylogenetic trees based on whole-genome sequence information.


# Mapping 

> Mapping is the process where it aligns our genes to the RNA-samples. The tool used is BWA, where it maps low-divergent sequences against a reference genome. 

# Reads Counting 

Last but not least, in order to find some results, we want to know the number of reads that map to different reads. To do that, we used Htseq, which is a Python package. 



References 
The quoted parts were taken by the Lab notes provided by course Genome AnalysiS 2019, UU.