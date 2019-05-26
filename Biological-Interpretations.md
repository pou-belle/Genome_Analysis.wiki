In this page, the questions from the manual and the analysis compared to the original paper will be presented. 

In order to start our study, the data needed to be preprocessed using FastQc and Trimmomatic. 
# Preprocess 
## FastQC

It is known that it is not recommended to use raw data directly to analysis. That's because the quality might not be the best possible and that might lead to errors for the interpretation of the results. 
For that reason, to our experiment, we used FastQC tool. 
This tool, according to the lab manual, is the ideal one for our study. It performs a simple analysis,>  providing an output where the user can be informed if the data are well-structured. 
>   
> The  general structure of FastQC file is as follows: 
> •	The first line starts  with  a '@' character and is followed by a sequence identifier and an optional description 
> •	The second line is the raw sequence letters.
> •	The third line begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
> •	The fourth line encodes the quality values for the sequence in Line 2. It is mandatory to contain the same number of symbols as letters in the sequence.

 
> The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error, i.e. that the base is incorrect. If P is the error probability, then:
>   P = 10-Q/10
>   Q = -10 log10(P)
> Most of the times the Quality Scores are often represented as ASCII Characters.

* How is the quality of your data? 


* What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
 
The quality was low since the study is based on metagenomics and the samples were direct taken by the environment. It is important to have the optimal quality of our data. 

***


## Trimmomatic

-  How many reads have been discarded after trimming? 
After trimming the results were better for analysis. 

-  How can this affect your future analyses and results? 
An important step in our study, since we are working with short-reads, is removing the low-quality samples since they are not important to our research.
The tool used for our analysis is Trimmomatic. > Trimmomatic is a command tool where is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. These adapters can pose a real problem depending on the library preparation and downstream application.  

* How is the quality of your data after trimming? 

ADD DIAGRAM OF DATA 

*  What do the LEADING, TRAILING and SLIDINGWINDOW options do? 
According to documentation: 

1.  SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below . threshold.
1. LEADING: Cut bases off the start of a read, if below a threshold quality	
1. TRAILING: Cut bases off the end of a read, if below a threshold quality


