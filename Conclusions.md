# Looking at the annotations and differences in expressions between bioleaching and continuous: 

Here we are trying to see how the bioleaching samples adapted to the acidic and metal-rich environments by looking at the genome of Mineral-Oxidizing Model Species Leptospirillum ferriphilum.


***

## From the paper: 

Adaptations mentioned are: 
**1. Energy conservation**
2. Carbon dioxide fixation
**3. Nitrogen fixation**
4. pH homeostasis mechanisms
**5. Metal resistance systems**
**6. Oxidative stress management**
**7. Chemotaxis and motility**
8. Quorum sensing and c-di-GMP
9. Biofilm formation

Bolded adaptations are the ones expressed by bioleaching samples more than continuous samples from Prokka Annotations. 

![image](https://github.com/ArisaKitagishi/GenomeAnalysis/assets/36506640/9cd425c7-c853-4284-8d1d-db5cb77964b9)

***

I will try to map and connect the adaptations and differences in gene expressions found in the paper and from my analysis. Although there are EggNOGmapper annotations as well, most of them are a bit confusing and too advanced terms for my knowledge, so I will focus on the Prokka annotations and compare the results of Prokka and paper. Also, we will ignore N/A and hypothetical proteins here. 

## From Prokka: 
**More highly expressed in bioleaching than continuous:**
02221 – Cbb3-type cytochrome c oxidase subunit CcoN1

> Energy conservation, can be used to directly reduce oxygen as a terminal electron acceptor. 

01742 – Cation efflux system protein CusA

> Metal resistance systems, Cus-like metal resistance systems
are part of the Acidithiobacillus ferrivorans SS3 mobilome that is thought to reflect
selective pressure by the presence of heavy metals

01745 – TolC family protein

> pH homeostasis mechanisms, TolC is an archetypal member of the outer membrane efflux protein (OEP) family which means these proteins are involved in export of small molecules and toxins across the outer membrane of Gram-negative bacteria.

01744 – Cation efflux system protein CusB

> Metal resistance systems

01537 – c-type cytochrome

> Energy conservation, Oxidative stress management

01743 – Cation efflux system protein CusA

> Metal resistance systems

00992 – flagellar biosynthesis protein FlhB

> Chemotaxis and motility

00993 – flagellar biosynthesis protein FlhB

> Chemotaxis and motility

00988 – flagellar biosynthetic protein FliO

> Chemotaxis and motility

01331 – Regulatory protein AtoC (PEP-CTERM-box response regulator transcription factor)

> Nitrogen fixation


**More highly expressed in continuous than bioleaching:**
01217 – Adenylylsulfate reductase subunit alpha

> Energy conservation

01137– L-ectoine synthase

> ?

01785 – DsrE family protein

> small soluble protein involved in intracellular sulfur reduction

02305 – Sulfite reductase [ferredoxin] (nitrite/sulfite reductase)

> Metal resistance systems(metabolism) iron–sulfur proteins that mediate electron transfer in a range of metabolic reactions

01218 – Adenylylsulfate reductase subunit beta

> ?

01784 – DsrE family protein

> small soluble protein involved in intracellular sulfur reduction


01782 – DsrE/DsrF/DrsH-like family protein

> small soluble protein involved in intracellular sulfur reduction


***


## From EggNOGmapper DIAMOND:
**More highly expressed in bioleaching than continuous:**
02221 – Belongs to the universal stress protein A family
01742 – Cation efflux system protein CusA
01745 – TolC family protein
01743 – Cation efflux system protein CusA
00993 – bacterial-type flagellum assembly
00988 – Membrane MotB of proton-channel complex MotA/MotB
01331 – PFAM MscS Mechanosensitive ion channel

**More highly expressed in continuous than bioleaching:**
01217 – amino acid
01137– Protein of unknown function (DUF721)
01785 – PD-(D/E)XK nuclease superfamily
01218 – Putative beta-barrel porin-2, OmpL-like. Bbp2
01784 – DNA polymerase III is a complex, multichain enzyme responsible for most of the replicative synthesis in bacteria.
01016 – Releases the supercoiling and torsional tension of DNA, which is introduced during the DNA replication and transcription, by transiently cleaving and rejoining one strand of the DNA duplex.
01782 – Superinfection immunity protein


***


## From EggNOGmapper HMM:

**More highly expressed in bioleaching than continuous:**
02221 – Belongs to the universal stress protein A family
01742 – ATP binding to DnaK
01745 – Thiopurine S-methyltransferase (TPMT)
01743 – Specifically methylates the N3 position of the uracil ring of uridine 1498 (m3U1498) in 16S rRNA
00993 – Required for formation of the rod structure in the basal body of the flagellar apparatus.
00988 – Membrane MotB of proton-channel complex MotA/MotB
01331 – Mechanosensitive ion channel

**More highly expressed in continuous than bioleaching:**
01217 – Amino acid permease
01016 – Releases the supercoiling and torsional tension of DNA


***


Conclusion:

At the end, both the paper and my results showed higher expression in metal resistance and motility related genes in bioleaching samples than continuous samples. 
I think overall I was able to replicate good results and have analyzed the samples well. It was surprising to see the motility having the biggest differential expression among the other adaptations both from the paper and from my results, but it is nice to see that I was able to come up with a result somewhat agreeable to the paper. Things I could have possibly done better are maybe trying the hmm in Prokka instead, although it looked like it was flawed from the debugging comments online. It would be also nice to have more understanding of biological functions so that I am better able to connect the dots in differential expression but I believe that is beyond the scope of this course. 

