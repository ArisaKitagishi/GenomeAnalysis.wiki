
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

use command: find _../ -name '\*bash\*.sh' | cpio -pdm dna/_ to grab just bash files from all directories bboth dna and rna (somehow also updates rna folder despite specifying dna) from the github directory in uppmax

Then, when updating github, use:

git add dna 

git add rna

git commit -m "message" 

git push 

_Created bash file for this in update.sh_

use command rm -f ./.git/index.lock to be able to use git rm again if it has fatal error about index file

RNA

2. Finished Trimmomatic and FastQC for trimmed

***

## **April 19 + 21:** 

**Goal:**

DNA

1. Finish EggNOG mapper for assembly annotation

2. Organize the questions for software and methods, start answering some. 

**Accomplished:**

***

## **April 24 + 25:** 

**Goal:**

DNA

1. Find BLAST strain, compare, and use ACT 

2. Answer some more questions regarding software and methods

3. Compare Analysis for RNA results and DNA results  

**Accomplished:**

## **April 26:** 

**Goal:**

1. Use Aligner (BWA), count reads (Htseq), and differential expression (Deseq)

2. Answer some more questions regarding software and methods

**Accomplished:**
