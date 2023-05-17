This page includes Analysis, discussion, and Q&A from the manual. 
The manual questions are labeled as "To think about: "

***

# 1. Genome assembly of PacBio reads using Canu 

Since we are looking at _de novo_ genome with long reads from PacBio DNA raw data, Canu is suited to use for Genome assembly in this study. Canu is a _de novo_ whole-genome shotgun (WGS) assembler designed for long-read sequencing technologies and can be implemented using the code as shown below: 

`canu -p canu_L_Ferri_combined -d $SCRDIR genomeSize=2.4m useGrid=false -pacbio $dna_rawdata`

where -p indicates the prefix for the output files, -d is for the directory of the outputs, genomeSize is the best estimate of genome size so that the Canu can efficiently run, (in our case, the paper provided a table containing the size of genome which is shown below so we can best approximate the size using the average in table), -pacbio is where the raw data for the dna file should be (this can change to -nanopore, -pacbio-hifi depending on which technology was used to obtain this raw data), and useGrid=false is recommended for our data to prevent the software from stopping the assembly due to a detection of low quality reads of the PacBio (recommended for Canu v2.0 or later). 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/f0776f92-6c62-4bf6-a2b7-5cad6a4165c5)

Canu also does reads quality control and reads preprocessing or trimming in the process. 
 
Canu manual link: https://canu.readthedocs.io/en/latest/quick-start.html

## Canu - To think about:
- What information can you get from the plots and reports given by the assembler (if you get any)?

> There are histograms that shows some kind of distinct vs total reads and plots that were created during reads preprocessing such as inputNoTrimReads, outputDeletedReads, etc. This helps in keeping track of the process of Canu. They are also saved in the images/ folder of GitHub. The information about trimming, correction, and unitigging can be found in the report produced by Canu. The report also contains some histograms of raw reads. 

- What intermediate steps generate informative output about the assembly?

> Trimming and unitigging steps generate informative outputs about the assembly as it is crucial to have good preprocessed reads and unitigging shows how overlapping reads were merged and how the ambiguities may be resolved through consensus. Thus, Canu outputs many plots in regards to trimming and report contains a lot of information about unitigging. 

- How many contigs do you expect? How many do you obtain?

> Two contigs were expected because the "Results and discussion" section in the paper mentions that the author found two polished contigs where contig 1 is around 2.57 mbp and contig 2 was 41kbp. Using Canu, I obtained two contigs where contig 1 has length of around 2.57mbp and contig 2 with length of around 2.6kbp. The contig 2 I obtained is much less than expected, but the contig 1 achieved very close size as expected size from the paper. The difference of size in the contig 2 from expectation is due to the unassembled sequences which contained around 37kbp. 

- What is the difference between a ‘contig’ and a ‘unitig’?

> Unitig is a unique contiguous sequence that has no conflicting overlaps while contig is a contiguous sequence that are made of unitigs. Contigs exaplanation extends better in the next question with provided figure. 

- What is the difference between a ‘contig’ and a ‘scaffold’?

> Contig consists of overlapped regions found in reads while scaffold consists of contigs and gaps that are created by inconsistent overlaps. I would like to borrow a figure mentioned in the lecture slides by Lisa which I thought explains the contigs and scaffolds really well visually. 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/50fefc9c-84c9-4f6d-9a50-1ba4ee0d2e98)

- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

> K-mer is a substring of length k of a sequence. In our study, it is probably preferable to use fairly big k-mer as we have long reads. On a side note, Canu weighs k-mers based on repetitiveness and 22-mers were used in untigging according to the report created by Canu. Shorter k-mer length means increase in computation time and overlaps are shorter and need to be compensated by higher coverage than a larger k-mer. However, larger k-mer produces less complex graph but sequence errors could mean no similar k-mers. 

# 2. Assembly quality assessment

It is a good idea to assess the quality of our assembly as it will most likely not be optimal. In order to do so, we will perform QUAST and MUMmerplot. This will help us understand the data better and rely on the assembly safer. 

## QUAST 

QUAST evaluates genome assembly with or without a reference genome to compare with. It also accepts multiple assemblies if needed. Although unnecessary, it is better to provide reference if possible. 

Link to the manual is: https://quast.sourceforge.net/docs/manual.html

To run QUAST to evaluate the genome assembly, use the code: 

`quast.py -o $SCRDIR -r $reference_path $dna_assembly`

-r takes the path to the reference fasta file and -o takes the path to output

where reference fasta file was provided to us via /proj/genomeanalysis2023/Genome_Analysis/2_Christel_2017/reference/OBMB01.fasta

The quast.py will output report.pdf which can be easily interpreted. 
Couple plots obtained through such file are below: 

1. Cumulative length (aligned contigs) 

> This plot shows how the cumulative length in kbp is similar throughout the contigs between the reference and ones from the Canu genome assembly we obtained. Since there are no big differences in the cumulative length, it is safe to say that the assembly is pretty good. 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/b11e19eb-cb8c-4ef9-baf5-94f63f326b79)

2. GC content

> This plot shows that GC contents in both the reference and in our genome assembly is close to identical, which most likely indicates that the assembly is good as well. 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/425db5fe-35f4-4c07-991f-852e96cf1de1)

## MUMmerplot

MUMmerplot uses mummer, nucmer, or promer outputs and create an alignment dot-plot comparing two aligned assemblies for their similarities. 
In my case, I decided to use nucmer outputs. 
In order to do so, use the codes:

`nucmer --prefix=ref_qry $reference_path $dna_assembly`

which creates nucmer outputs using reference and genome assembly. --prefix is your desired prefix for your output

`mummerplot ref_qry.delta -p mummerplot_output_nofilter_nolayout -R $reference_path -Q $dna_assembly --png`

where -p is the desired prefix for your output, -R takes the path to your reference file, -Q is your query genome assembly (fasta file) to generate a miltiplot based on its order and length information, and adding an option of --png allows the software to save a png file of the output for easier access and usage. 

Manual link is: https://mummer.sourceforge.net/manual/#mummerplot

Below is the output of MUMmerplot: 

> X-axis contains two contigs from the reference and y-axis contains two contigs as well from the genome assembly. The contig 1 from the genome assembly aligns well and connects fully with the reference, but the order is not sorted which creates this "leap" in the plot despite having good similarities. Please note that contig 1 from paper and genome assembly report showed that it had much larger lengths compared to contig 2 as discussed in Canu section. (contig 1 is around 2.57 mbp and contig 2 was 41kbp from the paper while contig 1 has length of around 2.57mbp and contig 2 with length of around 2.6kbp from my genome assembly) The differences in lengths explain why there is a small section in the plot for contig 2 and barely seen for query in y-axis because the length was much smaller. 

![mummerplot_output](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/a69a3cb9-005b-4b88-a4e8-f9d149f08202)

## Assembly evaluation - To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

> Measures such as N50 and N90 shows what contig length is needed such that using equal or longer contigs sum up to 50% or 90% (depending on the N number) of the bases in the genome assembly. But such measurements are not sufficient to assess the quality of the genome assembly. Combining other measures such as number of ORFs, completeness, etc. will significantly help evaluate the quality of an assembly. 

- How does your assembly compare with the reference assembly? What can have
caused the differences?

> My assembly is very similar to the reference assembly supported by the outputs from the QUAST and MUMmerplot. There are some differences in cumulative lengths and the order of the contig's regions. The cumulative lengths can be explained possibly through the unassembled sequences in Canu. Most likely, the reference assembly included the unassembled sequences in their contig 2 which caused some shift in cumulative lengths. In regards to the order, it was mentioned that there is a way to sort the contigs and fix this "leap" in the plot, but this was beyond the scope of this project. 

- Why do you think your assembly is better/worse than the public one?

> I think my assembly is worse because there is a need to sort the contigs in a way to fix the "leap" in the MUMmerplot output. 

# 3. Structural and functional annotation

After having the genome assembled, we can now obtain annotations for the genetic elements and find the biological information within those elements. In order to do so, we will use Prokka and EggNOGmapper. 

## Prokka
Prokka is a pipeline that combines various tools for annotation of prokaryotic genomes. 
It is perfect since our study is on bacteria which is a prokaryote! It uses both structural and functional annotation by utilizing the predictions and identifications of genetic elements encoded in the genome. 

To use Prokka, you can use the code below: 

`prokka --outdir $SCRDIR --prefix prokka_combined $dna_assembly`

--outdir is the path for your outputs, --prefix is the prefix of the output files you desire, and give the genome assembly .contigs.fasta file to the command as input

To further improve this, additional fasta file can be added. by using the option --protein, you can add a fasta file of trusted proteins to annotate from. By doing so, you will get less hypothetical proteins and more annotations for your genome assembly. 
It is possible to use NCBI to obtain protein fasta file of ML-04 and use it for the --protein option for better annotation.

In order to do so, use the code:

`prokka --outdir $SCRDIR --prefix prokka_combined_improved $dna_assembly --protein "$HOME/genomeAnalysis/dna/annotation/ml04_protein.faa"`

Please note that prokka will not take zipped files and gunzip must be used prior in order to use the file 

prokka manual: https://github.com/tseemann/prokka#invoking-prokka

## EggNOGmapper
EggNOGmapper is a tool for fast functional annotation of already predicted sequences for both genes and proteins using precomputed eggNOG-based orthology entries. It has an online web server, but I decided to use the command line version. 
There are two algorithms that can be used for EggNOGmapper which are HMM and DIAMOND.

EggNOGmapper manual: https://github.com/eggnogdb/eggnog-mapper/wiki/

### HMM 
_Accelerated Profile HMM Searches. Eddy SR. 2011. PLoS Comput. Biol. 7:e1002195._
HMM has better sensitivity than DIAMOND as it needs to have specified database for the annotation, use the code below:

`emapper.py -m hmmer -d Nitrospirae -i $dna_prokka -o emapper_prokka_gff_Nitrospirae --output_dir $SCRDIR --itype genome --genepred 'prodigal'`

-d option is to indicate which database to use, in order to find which databases are available, look in $EGGNOG_DATA_ROOT/hmmer after `module load hmmer`. Here, database if chosen for Nitrospirae which is the genus that Leptospirillum ferriphilum is in. -m option is used to indicate which algorithm to use. There are diamond, mmseqs, hmmer, no_search, cache, and novel_fams algorithms to choose from. Since we would like to use hmmer, just type -m hmmer. -i is the input gff file you obtained in prokka. -o is the prefix or the name of the output you desire, and --output_dir takes the path for your outputs to be directed to, and --itype indicates the type of data in the input file (-i file). This can be CDS, proteins, genome, or metagenome. --genepred 'prodigal' is used to use Prodigal for predictions. 

### DIAMOND
_Sensitive protein alignments at tree-of-life scale using DIAMOND. Buchfink B, Reuter K, Drost HG. 2021. Nature Methods 18, 366–368 (2021). https://doi.org/10.1038/s41592-021-01101-x_
DIAMOND is for fast and query for larger dataset, use the code below:

`emapper.py -m diamond --itype genome --genepred 'prodigal' -i $dna_prokka -o emapper_prokka_gff --output_dir $SCRDIR`

The options mean the same from the HMM version, but since we changed the -m option to diamond, we do not need to give a specific database. -m diamond will search seed orthologs using DIAMOND. 

## Annotation - To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?

> Prokka checks for features of prokaryotic genomes such as CDS, tmRNA, and tRNA while EggNOGmapper can detect features of  CDS, proteins, genome, or metagenome. Prokka is more reliable because it is made for prokaryotic genome and that is what we have. 

- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

> In my Prokka annotation, I got 1357 CDS, 1 tmRNA, and 21 tRNA while in the paper, there were 1846 CDS, 6 rRNA, 48 tRNA, and 1 tmRNA. 

1. Table from R using my Prokka annotation file to check the type distributions

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/74543e6e-cbc2-427f-aceb-b595f186bf9f)

2. Table from paper in regards to the number of CDS and RNA

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/9ab6ee80-535f-4dcd-bca9-c6cc0c00d8a6)

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

> Because eukaryotes have a lot of non-coding genes unlike prokaryotes which makes the analysis and annotation much harder as there is need to also identify and annotate so much of non-coding genes. 

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

> In the Prokka annotation, there are 1348 hypothetical proteins. This can be due to lack of functional annotation in the databases used and it could not find a gene that is similar enough to annotate the functions. This problem can be alleviated by using a fasta file of trusted proteins to annotate from which has clear homology. 

- How can you evaluate the quality of the obtained functional annotation?

> One way to check is to see the amount of hypothetical proteins. By using the improved method mentioned in the Prokka section, the hypothetical proteins reduced to 876.   

- How comparable are the results obtained from two different structural annotation
softwares?

> A lot more significant functions (p-value > 0.05) were found using Prokka compared to EggNOGmapper. Before filtering, Prokka found 2632 genetic elements, EggNOGmapper (HMM) found 1654 geentic elements, and EggNOGmapper (DIAMOND) found 2159 genetic elements. But after filtering which were significant with top most upregulated and downregulated, prokka had more profound annotations than EggNOGmapper (HMM and DIAMOND).

# 4. Synteny comparison with a closely related genome

Sequence homology can help us compare two organisms to see how similar they are at protein or gene level. I chose ML-04 to compare as this was one of the mentioned organism in the paper and appear in the BLAST dendrogram that is mentioned in the paper's BioProject page.
To visualize the synteny between ML-04 and my genome assembly, we need to obtain the complete genome fasta of ML-04 from NCBI first. Please note that Firefox might be needed to perform this action.
Then, we can use blastn (basic local alignment search tool for nucleotides) to align them using the code below:

`blastn -query $dna_assembly -subject $blast_strain -outfmt 6 -out blastn.txt`

where -query is your assembled dna, -subject is the subject genome you found in NCBI or BLAST, -out is the name of your output you desire, and -outfmt 6 formats your output as such: https://www.metagenomics.wiki/tools/blast/blastn-output-format-6

Then module load artemis and run ACT on a software such as MobaXterm that allows interactive windows and input the same query, subject, and then the blastn output file. 
By doing so, synteny as shown image below should appear. 

## Synteny with ML-04:

![act_2](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/590f6b68-6902-4c0c-9995-ba25e46370b6)

It seems that the contig are kept in order except some inverted (blue lines) ones, but the one region (1/4 of the whole contig) is moved or switched. This may be due to inversion mutation or duplication. From this ACT output, I can say that the synteny is fairly kept and both bacteria evolved similarly besides a section of gene region where there might have been duplication. 

## Homology search - To think about:
- How relevant is the output format that you choose?

> The output format for blastn should not matter much. It still worked with just using .txt file as output format. Most of the time I noticed that the output format do not matter unless specified similar to bash files. But it has been very important if the specific file is in fasta format or similar. It is very hard to determine besides trial and error for me. 

- How important is the number of threads when you blast against a database, or
against a particular sequence?

>  It is very important if the database is very huge as increasing the number of threads should help in making the process faster, otherwise it can take a very long while. 

# 5. Reads preprocessing: trimming + quality check (before and after)

It is crucial to remove low-quality base-calls and present adapters from the reads when working with short-reads. Thus, we use FastQC for quality check to compare how trimming effectively improved the quality of short reads and use trimmomatic on the Illumina short reads raw RNA data we have. 

Using FastQC:

`fastqc --outdir $file_path $y`
where --outdir is the path for your outputs and input is your raw RNA short reads. I recommend using for loop and storing each results in different folders for better access. 

Using Trimmomatic: 

`trimmomatic PE -phred33 $rna_rawdata_forward $rna_rawdata_reverse "${file}_paired_1.fastq.gz" "${file}_unpaired_1.fastq.gz" "${file}_paired_2.fastq.gz" "${file}_unpaired_2.fastq.gz" ILLUMINACLIP:$TRIMMOMATIC_ROOT/adapters/TruSeq3-PE.fa:2:30:10:2:True LEADING:3 TRAILING:3 MINLEN:36 SLIDINGWINDOW:4:15`

The option PE is for paired-end, LEADING: Cut bases off the start of a read, if below a threshold quality, TRAILING: Cut bases off the end of a read, if below a threshold quality, MINLEN: Drop the read if it is below a specified length, SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold.

## Before Trimming: Forward strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/4f62c398-3d94-4613-ab63-0b900c82f401)

## Before Trimming: Reverse strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/b971d2bb-f401-4b92-a764-6c843ce7cc89)

## After Trimming: Forward strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/589fd4a5-8098-4025-bc61-64625dee9e16)

## After Trimming: Reverse Strand

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/6f5b885d-fd91-45f4-a56b-7e75df200cfe)

There is a substantial improvement especially in forward strands after trimming as seen from the FastQC outputs above. 

## Reads quality control - To think about:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

## Reads preprocessing - To think about:
- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

# 6. Mapping and counting RNA seq reads, and analyzing differential expression

## Mapping

Aligning reads against a reference genome can help with finding the reads coverage and improve the assembly. In addition, it can help us perform differential expression to find reads that shows significant function or adaptations. 
BWA will be used for mapping low-divergent sequences against a reference genome that do not have exon-intron structure which works for our bacteria genome. 

To do so, use the code 

`bwa mem -t 5 $SNIC_TMP/canu_L_Ferri_combined.contigs.fasta $paired_1 $paired_2 | samtools sort -@ 4 -m 10G -O bam -o $SNIC_TMP/${file}_sorted_bwa.bam `

## counting RNA seq reads
Counting reads after mapping to a reference can hellp in identifying different genomic features. To do so, we will use HTSeq by runnning the code: 

`htseq-count -f bam -r pos -s reverse -t CDS -i ID ${alignments}/*.bam $prokka_gff > "${file_path}/combined_output"`

## Analyzing differential expression
After mapping and counting reads, we can compare the gene expression between samples and map against each gene. This can be done by using DESeq2 which is deseq2.R in codes folder of GitHub repo. Below are some outputs from it. 

### plotMA
In this plot, the blue dots are the significant log fold change values that has p-value > 0.05. It shows the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples in the DESeqDataSet according to the tutorial link: http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html

The values that are below the 0 axis are downregulated while ones above are upregulated. 
In my case, there were 363 that were downregulated and 368 that were upregulated disregarding the p-values on each.

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/8f96fdd6-f344-47e2-921e-250a1f861bde)

### HeatMap

Then, heatmap was created using the significant changes and finding the gene names and functions using the annotations obtained from earlier part of this project (prokka and eggNOGmapper). Heatmap shows how the two conditions affect the expression of certain genes or how upregulated and downregulated they are compared to the other condition. I decided to pick top 10 positive log2FoldChange values that has significant p-values and top 10 negative log2FoldChange values that has significant p-values. I decided to use varianceStabilizingTransformation (VST) because it worked well. 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/dbd4e207-8604-4085-800b-74963793a4ba)

### HeatMap Functions

Here are the lists of functions annotated and found within the top 20 chosen genes. 
Discussion will be in conclusion where there will be comparison between the obtained annotations and results from the paper. 

**Using Prokka annotations**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/0505f236-63e0-452e-8777-b978ce9eb764)

**Using _IMPROVED_ Prokka annotations**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/fc62f1a5-60a9-4be4-837d-ee6f6ab451ca)

**Using EggNOGmapper DIAMOND**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/9403764e-8ba2-4f25-8e7d-72285c9f3e3d)

**Using EggNOGmapper HMM**

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/4d47ac4a-bc55-4c7b-85b0-8d78e87fbc1c)

### plotPCA

Using plotPCA, it is clear that there is a cluster that separates the two conditions: bioleaching and continuous. 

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

