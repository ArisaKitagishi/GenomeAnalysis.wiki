The manual questions are labeled as "To think about: "

***

# 1. Genome assembly of PacBio reads using Canu 



To think about:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

# 2. Assembly quality assessment

## QUAST 
![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/b11e19eb-cb8c-4ef9-baf5-94f63f326b79)

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/425db5fe-35f4-4c07-991f-852e96cf1de1)

## MUMmerplot
![mummerplot_output](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/a69a3cb9-005b-4b88-a4e8-f9d149f08202)

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

# 3. Structural and functional annotation

## Prokka


## EggNOGmapper
There are two algorithms that can be used for EggNOGmapper which are HMM and DIAMOND

### HMM
To use HMM which has better sensitivity, use the code below:

`emapper.py -m hmmer -d Nitrospirae -i $dna_prokka -o emapper_prokka_gff_Nitrospirae --output_dir $SCRDIR --itype genome --genepred 'prodigal'`

which chooses database for Nitrospirae which is the genus that Leptospirillum ferriphilum is in. 

### DIAMOND
To use DIAMOND for fast and query for larger dataset, use the code below:

`emapper.py -m diamond --itype genome --genepred 'prodigal' -i $dna_prokka -o emapper_prokka_gff --output_dir $SCRDIR`

To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?

# 4. Synteny comparison with a closely related genome

## Synteny with ML-04:

![act_2](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/590f6b68-6902-4c0c-9995-ba25e46370b6)

It seems that the main contigs are kept in order, but the order of contig is switched. This may be due to inversion mutation. 

# 5. Reads preprocessing: trimming + quality check (before and after)

## Before Trimming: Forward strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/4f62c398-3d94-4613-ab63-0b900c82f401)


## Before Trimming: Reverse strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/b971d2bb-f401-4b92-a764-6c843ce7cc89)

## After Trimming: Forward strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/589fd4a5-8098-4025-bc61-64625dee9e16)

## After Trimming: Reverse Strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/6f5b885d-fd91-45f4-a56b-7e75df200cfe)

To think about:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

To think about:
- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

# 6. Mapping and counting RNA seq reads, and analyzing differential expression

## Mapping

## counting RNA seq reads

## analyzing differential expression

### plotMA

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/8f96fdd6-f344-47e2-921e-250a1f861bde)

### HeatMap

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/dbd4e207-8604-4085-800b-74963793a4ba)

### HeatMap Functions

**Using Prokka annotations**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/0505f236-63e0-452e-8777-b978ce9eb764)

**Using _IMPROVED_ Prokka annotations**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/fc62f1a5-60a9-4be4-837d-ee6f6ab451ca)

**Using EggNOGmapper DIAMOND**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/9403764e-8ba2-4f25-8e7d-72285c9f3e3d)

**Using EggNOGmapper HMM**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/4d47ac4a-bc55-4c7b-85b0-8d78e87fbc1c)

### plotPCA

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/9f40afe6-29b2-4253-9702-7832ba92f4c4)

To think about:
- What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?

To think about:
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does
DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?

Post-mapping Analysis: 

To think about:
- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the
fastq quality?
- How are these variants distributed along the genome?

# Extra Analyses: 
1. Assembly refinement and comparison with other software 
2. Annotation refinement (verification and improvement)
3. Analysis of metabolic and other functional capabilities 
4. Comparative genomics: comparison of genes in common with 1 or more species 
5. Identification of other sequences within the genome (promoters, repeats, mobile elements, etc.)
6. Deeper Analysis of the differential expression results: e.g. thorough evaluation of the systems and genes that are differentially expressed, comparison with the results in the published paper