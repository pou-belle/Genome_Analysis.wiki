
# Background
It is well known that some marine areas have low dissolved oxygen concentrations that are called dead zones. This phenomenon can have serious effects on the economy and ecology. For that reason, this paper examines samples from bacterioplankton taken by different environmental conditions. 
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
 > 	The first line starts  with  a '@' character and is followed by a sequence identifier and an optional description 
 > 	The second line is the raw sequence letters.
 > 	The third line begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
 > 	The fourth line encodes the quality values for the sequence in Line 2. It is mandatory to contain the same number of symbols as letters in the sequence.

 
> The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error, i.e. that the base is incorrect. If P is the error probability, then:
>   P = 10-Q/10
>   Q = -10 log10(P)
> Most of the times the Quality Scores are often represented as ASCII Characters.

* The images below show the before and after the trimming process of the RNA samples.
 <a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/before.png" align="center" height="400" width="400" ></a>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/after.png" align="center" height="400" width="400"></a>

***

### Reads Preprocessing

An important step in our study, since we are working with short-reads, is removing the low-quality samples since they are not important to our research.
The tool used for our analysis is Trimmomatic. > Trimmomatic is a command tool where is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. These adapters can pose a real problem depending on the library preparation and downstream application.  


*  What do the LEADING, TRAILING and SLIDINGWINDOW options do? 
According to documentation: 

1.  SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below. threshold.
1. LEADING: Cut bases off the start of a read, if below a threshold quality	
1. TRAILING: Cut bases off the end of a read, if below a threshold quality


#  Metagenome Assembly 

There is multiple software for the metagenome assembly. In our research, we used Megahit. 
> Megahit is designed for large and complex metagenomics reads.
It is important to check if our assembly is good. In order to achieve that, we used Metaquast. 
Metaquast compares our assembly  to a reference genome.  

<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/metquastfirsttt.png" align="center" height="400" width="400"></a>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/alignmetaquast.png" align="center" height="400" width="400"></a>

In the diagrams above, the right diagram is the GC content is at 60% implying the existence of actinobacteria. The left diagram shows the best coverage value among all assembles. The diagram has this form because we do not have a lot of contigs.
Here are some statistics of the first metaquast report: 

| Genome statistics  | final.contigs |
| ------------- | ------------- |
| Genome fraction (%) | 0.049 |
|Duplication ratio | 1.598 |
|Largest alignment  |  2489  |
|Total aligned length |	34612 |

Statistics of the second metaquast report: 

|Genome statistics | final. contigs |
| ------------- | ------------- |
|Genome fraction (%) | 0.032 |
|Duplication ratio | 1.548 |
|Largest alignment  |  1387  |
|Total aligned length |	23777 |

These statistics are responsible for the form of our diagrams. 

# Binning 

> Binning is the process of classifying those contigs into different organisms to reconstruct genomes. For this step, we used Metabat. This bioinformatics tool integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency. 
>  So as to verify if each bin is only by one genome, or to check if we have one genome per bin or if it is still a mix, we have to evaluate the bins. In order to achieve that, we used CheckM. > CheckM is a tool where it calculates the estimated completeness, contamination and it gives a taxonomic ID. 
<html>
<br>
<br>
<br>
<br
<br>
<br>
</html>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/ckecM1.png" align="center" height="500" width="600"  ></a>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/ckecM1.png" align="center" height="500" width="600"  ></a> 
<html>
<br>
<br>
<br><br<br>

</html>
 
In some bins the contamination percentage is above 100%, implying that the bin is a mixture of 2 or 3 species. The strain heterogeneity differs from 0 to 100, when 100 means that all markers are present. 

#  Annotation 

 > Annotation is the process where it predicts what genetic elements can be encoded. For this process, we use Prokka. This tool predicts and identifies genetic elements encoded in the genome.  > For this process, we used Prokka. Prokka is a tool where it predicts and identifies genetic elements encoded in the genome. The results following are random samples from our research found in the output of the files. We can be informed about the type of organisms, the number of contigs, bases, genes, etc about the organism.

 
| organism Genus species strain | organism Genus species strain | Genus species strain |
|-------------------------------|-------------------------------|----------------------|
| contigs: 220                  | contigs: 360                  | contigs: 799         |
| bases: 993108                 | bases:2119145                 | bases: 3833306       |
| CDS: 1052                     | CDS: 2550                     | CDS: 4672            |
| gene: 1064                    | gene: 2598                    | gene: 4754           |
| tRNA: 11                      | tRNA: 45                      | rRNA: 3              |
| tmRNA: 1                      | rRNA: 3                       | tRNA: 79             |


# Phylogenetic Placement of Bins

Since our data were extracted directly from the environment, it is not clear with which organisms are we working with. For that reason, we have to construct the phylogenetic tree. >  Phylophan reconstructs highly accurate and resolved phylogenetic trees based on whole-genome sequence information.
The trees following were visualized using an online tool, iTOL.It has almost 3000+ nodes. Below the trees, there is a table where some samples of our research were taken and be compared with the next nodes of the trees. 
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/phylophlan1_tree.png" align="center" height="500" width="600"  ></a>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/phylophan2.png" align="center" height="500" width="600"  ></a>
<html>

| prokka1_1           | prokka1_8                                  | prokka1_5                       | prokka2_9                     | prokka2_15                                    | prokka2_4                                  |
|---------------------|--------------------------------------------|---------------------------------|-------------------------------|-----------------------------------------------|--------------------------------------------|
| t637000115          | t644736322                                 | t639633001                      | t643692024                    | t649633083                                    | t64334858                                  |
| Frankia alni ACN14a | Acidimicrobium ferrooxidans ICP, DSM 10331 | Acidothermus cellulolyticus 11B | Gemmatimonas aurantiaca T-27T | Planctomyces brasiliensis IFAM 1448, DSM 5305 | Thermodesulfovibrio yellowstonii DSM 11347 |



# Mapping 

> Mapping is the process where it aligns our genes to the RNA-samples. The tool used is BWA, where it maps low-divergent sequences against a reference genome. 

# Reads Counting 

Last but not least, in order to find some results, we want to know the number of reads that map to different reads. To do that, we used Htseq, which is a Python package. The diagrams below were created using MultiQC. It is clear that most of our genes are not aligned, which means that the genes are not active.

<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/htseq_assignment1.png" align="left" height="300" width="300"  ></a>
<a href="url"><img src="https://github.com/pou-belle/Genome_Analysis/blob/master/images/htseq%20multi.png" align="left" height="300" width="300"  ></a>
<html>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br><br>
<br>
<br><br>
<br>
<br><br>
<br>
<br>
</html>


# References 
The quoted parts were taken by the Lab notes provided by course Genome AnalysiS 2019, UU.

***
