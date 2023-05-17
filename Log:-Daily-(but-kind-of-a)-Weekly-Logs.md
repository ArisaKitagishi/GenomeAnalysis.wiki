
***

## **March 27 + 28 + 29:** 
- working on Github Wiki and refining project plan! 

***

## **April 13 + 14:** 
**Goal:**
1. Finish Project Plan 

DNA:

2. Use Canu for DNA Assembly using raw data provided in /proj/genomeanalysis2023/Genome_Analysis/2_Christel_2017/DNA_raw_data

RNA:

3. Apply FastQC and TRimmomatic to raw data provided in /proj/genomeanalysis2023/Genome_Analysis/2_Christel_2017/RNA_raw_data

**Accomplished:**

Finished Project Planning (GitHub Wiki)

DNA: 
1. Used Canu for DNA Assembly
2. Used Prokka for Annotation (make sure to delete the directories if rerunning because --outdir in prokka command will fail if the dir exists)
3. Used Quast and Mummerplot with DNA assembly, referenced provided fasta reference in shared folder
4. NGAx - with coreection, removes/filters errors NGx - without correction

RNA:
1. Used FastQC on raw data 
***

## **April 18:** 
**Goal:**
1. Link GitHub, fill up the form for GitHub, and create bash file to update GitHub easier

RNA 

2. Finish Trimmomatic, FastQC for trimmed

**Accomplished:**
1. Used ssh to clone github, created bash for easy updating to GitHub (update.sh), submitted form for GitHub!

add ~/.ssh/config file and then cd to the folder and then git clone git@github.com:ArisaKitagishi/GenomeAnalysis.git

use command: find _../ -name '\*bash\*.sh' | cpio -pdm dna/_ to grab just bash files from all directories bboth dna and rna (somehow also updates rna folder despite specifying dna) from the github directory in uppmax (did not rlly work well but leaving the command line for future reference)

use command rm -f ./.git/index.lock to be able to use git rm again if it has fatal error about index file

RNA

2. Finished Trimmomatic and FastQC for trimmed

***

## **April 19:** 

**Goal:**

DNA

Finish EggNOG mapper for assembly annotation


**Accomplished:**

Ran EggNOG mapper with diamond 

***

## **April 24 + 25:** 

**Goal:**

DNA

1. Find BLAST strain, compare, and use ACT 

2. Compare Analysis for RNA results and DNA results  

3. Try other EggNOG methods 

4. Check outputs for trimmed if quality are bad at the beginning or end

5. map trimmed RNA reads using bwa and then do post-map analysis using samtools

**Accomplished:**

1. used bwa index to the reference fasta file in /proj/genomeanalysis2023/Genome_Analysis/2_Christel_2017/reference/OBMB01.fasta by copying this fasta to my directory mapping/reference

2. Ran bwa with bwa aln and sampe (set up but need to fix trimmed inputs)

3. ran trimmomatic with additional parameters LEADING:3 TRAILING:3 MINLEN:36 SLIDINGWINDOW:4:15

4. Ran eggnog and hmmer version for functional annotation (with dna assembly output, prokka.gff) 

5. Check taxonomy in NCBI https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=1048260

6. Paper source: https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJEB21703

7. ran ACT, saved pic, artemis can be improved using circlator

8. Use firefox for the BLAST list

9. ran BWA mem and samtools (failed(?) too dum to realize I needed samtools view to see bam file created by samtools sort) 

## **April 26:** 

**Goal:**

1. Use Aligner (BWA), count reads (Htseq), and differential expression (Deseq)

**Accomplished:**

1. Trying to fix BWA mem and samtools (very painful, but looks okay now)

This might help: https://www.uppmax.uu.se/support/user-guides/how-to-use-the-nodes--own-disk/

2. Set up HtSeq (that didnt work) and Deseq (R studio)

## **April 28 to May 17:** 

**Goal:**

1. Use count reads (Htseq) and differential expression (Deseq)

2. Answer some more questions regarding software and methods, put some results maybe

3. Finish Presenation 

4. Finish Wiki

**Accomplished:**

1. Fixed Htseq and Deseq

2. Incorporated EggNOGmapper to deseq