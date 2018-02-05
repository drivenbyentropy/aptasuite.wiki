AptaSUITE includes [AptaTRACE](https://www.ncbi.nlm.nih.gov/pubmed/27467247), a novel approach for the identification of sequence-structure binding motifs in HT-SELEX derived aptamers. Our approach leverages the experimental design of the SELEX protocol and identifies sequence-structure motifs that show a signature of selection. Because of its unique approach, aptaTRACE can uncover motifs even when these are present in only a minuscule fraction of the pool. Due to these features, this method can help to reduce the number of selection cycles required to produce aptamers with the desired properties, thus reducing cost and time of this rather expensive procedure.

## Graphical User Interface
Use the ``Motif Analysis`` tab to run AptaTRACE on the current datasets.

## Command Line Interface

### Required Input Data
AptaTRACE takes as input the sequenced portion of each round of selection to be analyzed as computed by AptaPLEX (`-parse`) as well secondary structure information for each individual species in the pool. This structural information must be computed prior to running AptaTRACE. For this, the secondary structure prediction tool [CapR](https://github.com/fukunagatsu/CapR) has been ported to Java. In order to predict the secondary structure profiles, AptaSUITE is called with the following parameters

**For AptaSUITE v0.4.3 and higher:**
```
java -jar aptasuite.jar -predict structure -config /path/to/configuration/file 
```
**For AptaSUITE v0.4.2 and lower:**
```
java -jar aptasuite.jar -structures -config /path/to/configuration/file 
```
Note that by default, this call only needs to be performed once for each experiment. Consecutive calls to AptaTRACE will load the structure data from disk. AptaTRACE can be called within AptaSUITE as follows:
```
java -jar aptasuite.jar -trace -config /path/to/configuration/file 
```

### Mandatory Configuration File Parameters
AptaTRACE comes with sensible default parameters and tends to work well out of the box without having to specify any additional values.

### Default Parameters
Additional parameters can be controlled with the following options.
```bash
# Defines the size of the k-mers that will be used during the motif 
# extraction procedure of AptaTRACE. In other words, it defines the initial motif
# size
Aptatrace.KmerLength = 6

# Occasionally, motifs might co-occur within the same aptamer or aptamer family. 
# In order to better understand this relationship, we have developed a post-processing 
# add-on that uncovers these relationships. To activate this option, the this parameter
# has to be set to True.
Aptatrace.FilterClusters = True

# If, in addition to the motifs, a list of all aptamers that contain the motif are to 
# be saved in a separate file, set this parameter to true.
Aptatrace.OutputClusters = True

# AptaTRACE uses a background model to identify statistically significant changes 
# in secondary structure contexts. This model is generated from aptamers which do 
# not undergo selection and are therefore present in small numbers in the pools. 
# The parameter alpha specifies which sequences should be included in the background 
# model, i.e. all sequences whose number of occurrences is smaller than, or equal 
# to this value are taken into account.
Aptatrace.Alpha = 10
```

### Output Format
AptaTRACE is designed to identify k-mers with significant context shifting scores and to group these into meaningful motifs. AptaTRACE's outputs all results in the folder `results` which is created in the `Experiment.projectPath` directory as specified in the configuration file. For each specific set of parameters, AptaTRACE creates a subfolder in the form of "k"+`Aptatrace.KmerLength`+"alpha"+`Aptatrace.Alpha`. In that folder, for each identified cluster, AptaTRACE generates the following files:
* aptatrace_K_clusX.txt: Score and k-mers constituting the motif
* aptatrace_K_clusX_pwm.txt: Sequence logo frequencies
* aptatrace_K_clusX_pwm.pdf: Sequence logo of the motif
* aptatrace_K_clusX_context.txt: Context trace probabilities
* aptatrace_K_clusX_context.pdf: Context trace of the motif
* aptatrace_K_clusX_aptamers.txt: Aptamers matching this motif
Here, X stand for the cluster number starting from 1 in increasing order accoring to their statistical significance, and K is the k-mer length. In what follows, a detailed description of each of these files content is provided:

#### aptatrace_K_clusX.txt
This file contains the statistical significance of the seed k-mer's p-value, followed by the set of k-mers constituting the motif and their alignment configuration.<br>
**File Format:**
```txt
SEED-P-VALUE SEED-LAST-POOL-PROPORTION
SEED-KMER SEED-ALIGNMENT	
KMER1 KMER1-ALIGNMENT
.
.
.
KMERn KMERn-ALIGNMENT
```

**Example:**
```
7.65103e-24	1.09%
GTTAAG	--GTTAAG--
TGGTTA	-TGGTTA---
GGTTAA	-GGTTAA---
CCGTTA	CCGTTA----
GTTAAC	--GTTAAC--
GTTAAA	--GTTAAA--
CGTTAA	-CGTTAA---
TTTAAG	--TTTAAG--
TTAAGA	---TTAAGA-
TAAGAA	----TAAGAA
```
***
#### aptatrace_K_clusX_pwm.txt
This file contains the PWM representing the motif. The first line is the header describing the content of each column. The first column contains the positions of the PWM whereas the remaining columns represent the order of the nucleotides in the file. The following lines contain the positions and the frequencies of the nucleotides as indicated in the header.<br>
**Example (motif of length 10):**
```
PO A G T/U C
1 0.01 0.79 0.19 0.01
2 0.00 0.10 0.89 0.00
3 0.00 0.00 1.00 0.00
4 0.90 0.00 0.10 0.00
5 0.93 0.05 0.01 0.01
6 0.22 0.53 0.05 0.20
```
***
#### aptatrace_K_clusX_pwm.pdf
This file contains the sequence logo in PDF format corresponding to the aptatrace_K_clusX_pwm.txt described above. <br>
**Example (motif of length 6):**<br>
<img src="https://www.ncbi.nlm.nih.gov/CBBresearch/Przytycka/software/aptatools/images/pwm.png" alt="PWM" width="300"/>
***
#### aptatrace_K_clusX_context.txt
This file contains the context trace over the selection cycles of a motif. The first line is the header where the first column contains the selection cycle id followed by the probability the motif occurring in a particular secondary structure context. The contexts H,B,I,M,D, and P correspond to Hairpin, Bulge Loop, Inner Loop, Multiple Loop, Dangling End, and Paired. The following lines contain the context probabilities for each round and context as specified in the header.<br>
**Example (motif of length 6):**
```txt
RD	H	B	I	M	D	P
Round0	0.245	0.040	0.141	0.063	0.015	0.497
Round1	0.243	0.041	0.139	0.063	0.016	0.498
Round2	0.247	0.041	0.138	0.062	0.015	0.497
Round3	0.254	0.038	0.138	0.061	0.015	0.495
Round4	0.260	0.039	0.136	0.059	0.017	0.489
Round5	0.274	0.037	0.131	0.059	0.018	0.481
Round6	0.302	0.037	0.120	0.056	0.019	0.465
Round7	0.341	0.034	0.106	0.053	0.021	0.445
Round8	0.395	0.029	0.087	0.046	0.025	0.418
Round9	0.447	0.025	0.067	0.040	0.027	0.393
Round10	0.490	0.022	0.049	0.035	0.028	0.376
```
***
#### aptatrace_K_clusX_context.pdf
This file contains the above described Motif Context Trace in PDF form. Each column corresponds to a selection cycle whereas the letters H,B,I,M,D, and P correspond to the contexts Hairpin, Bulge Loop, Inner Loop, Multiple Loop, Dangling End, and Paired. The height of each letter is proportional to their probability of occurrence in the pool.<br>
**Example:**<br>
<img src="https://www.ncbi.nlm.nih.gov/CBBresearch/Przytycka/software/aptatools/images/context_trace.png" alt="PWM" width="300"/>
***
#### aptatrace_K_clusX_aptamers.txt
This file contains all aptamers (including primers) from the last selection cycle in which the particular motif was identified.Specifically, it represents the set of aptamers that contain at least one of the kmers constituting the corresponding motif. The aptamers are sorted in decreasing order based on their frequency in that selection cycle (second column). The third columns show reads per million (RPM) measure and the fourth column show the proportion of the aptamers in the last selection round. Only aptamers with frequencies larger than than `Aptatrace.Alpha` are considered.<br>
**Example**<br>
```txt
GGGAGGACGATGCGGAGTTAAGTCGGTGGCTTGGCGGTGAGGGCTGCTGCTTCGGCAGACGACTCGCCCGA	6181	1545	0.15%
GGGAGGACGATGCGGCGTGAAACTATCCTTTAAGAAGGTCAGTGTGTACTAGCGCCAGACGACTCGCCCGA	5701	1425	0.14%
GGGAGGACGATGCGGGCCGTTAGGGCGGCGTATAATCCGTGTACTATATTTGAGGCAGACGACTCGCCCGA	4901	1225	0.12%
GGGAGGACGATGCGGCCACCAGCCCGAGGTCGTTTGATTATGGTTAACACGTGACCAGACGACTCGCCCGA	1786	446	0.04%
GGGAGGACGATGCGGCGGCGCAGCGACCTGTGGTTAAACGTCGGCGGCCGCTTGGCAGACGACTCGCCCGA	1656	414	0.04%
GGGAGGACGATGCGGGTTAACGCCCGTCTCCCGTGTCAGTGGGTCTAGTGCGATGCAGACGACTCGCCCGA	1389	347	0.03%
GGGAGGACGATGCGGGGGCACAGAAATGTGGCGCTGCTTGCCAATGTTAAAGAGCCAGACGACTCGCCCGA	1365	341	0.03%
GGGAGGACGATGCGGTGGAGGTTAAGTCCCCGCAAATACATACCTTGGTGGGCAGCAGACGACTCGCCCGA	1321	330	0.03%
GGGAGGACGATGCGGCGCCTAATCTCAAGTTAACGGGGTGGCACCGCTTTCAATCCAGACGACTCGCCCGA	1318	329	0.03%
GGGAGGACGATGCGGCAGCGTTTTCCTTCTGTTAAGGGTGAAGTCATGTGCCTCACAGACGACTCGCCCGA	1199	299	0.03%
.
.
.
```