# Abstract
Marine areas are well known for having low dissolved oxygen concentrations. Having this situation, it is possible for deleterious effects on ecology and economics to exist.
One of the largest of these coastal dead zones occurs on the continental shelf of the northern Gulf of Mexico (nGOM),
which results from eutrophication-enhanced bacterioplankton respiration and strong seasonal stratification. The main search of this paper is the suggested roles for these organisms in the breakdown of complex organic matter.


# Analysis and Software
The main steps of the analysis are:
1. Metagenomic assembly
2. Binning of assembly
3. Phylogenetic placement of bins
4. NA expression analysis of assembled genomes

The software and the approximate running time for the above steps are the ones below:
* Reads Quality Control -**FastQC**
_Running Time:_~ 15 min
* Reads preprocessing-**Trimmomatic**
_Running Time:_  - 
* DNA assembly-**Megahit**
_Running Time:_ ~ 6 h (2 cores)
* Binning-**Metabat**
_Running Time:_< 30 min (2 cores)
* RNA assembly-**CheckM**
_Running Time:_~ 2 h (2 cores)
* Assembly evaluation -**Quast**
_Running Time: _45 min (2 cores)
* Annotation-**Prokka**
_Running Time_: ~ 1 h (2 cores)
* Phylogenetic placement-**PhyloPhlan**
_Running Time_:~ 6 h (2 cores)

_ _Extra analysis:__
_*  Abundance of different organisms/ bins._
_*  Refine taxonomic ID of assembled genomes._
_* Metabolic pathway reconstructions for chosen bins_
_*  Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc)._
_*  Comparisons across bins (pathways, expression certain genes groups, etc)._
_* Comparative genomics of bins_
_* Ortholog gene clustering of bins will be based on: _
_The software and the running time that are about to be used in the Extra Analysis Part will be soon updated._

# Data Handling 
DNA and RNA were sequenced separately, six samples per lane, with Illumina HiSeq 2000 chemistry to generate 100 bp, paired-end reads (180 bp insert size) at the Argonne National Laboratory Next Generation Sequencing Facility. The data are available at the NCBI SRA repository under the BioSample accession numbers SAMN05791315 to SAMN05791320 (DNA) and SAMN05791321 to SAMN05791326 (RNA). DNA sequencing resulted in a total of 416,924,120 reads that were quality trimmed to 413,094,662 reads after adaptors were removed using Scythe (https://github .com/vsbuffalo/scythe), and low-quality reads (Q   30) were trimmed with Sickle (https://github.com/ najoshi/sickle)

# Timeline 
The timeline that I will follow in order to complete this experiment will be based on the provided one, but faster. 

* **29/03-4/04** Project Planning 
* **5/04- 12/04** Assembly 
* **13/04-24/04** Binning 
* **25/04- 2/05** Bin Assesment + annotation 
* **3/05- 7/05** RNA Mapping 
* **8/05-13/05** Phylogeny

# Project Organization 
This part will be updated as soon as I start working on the project.
