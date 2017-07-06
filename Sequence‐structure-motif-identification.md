AptaSUITE includes AptaTRACE, a novel approach for the identification of sequence-structure binding motifs in HT-SELEX derived aptamers. Our approach leverages the experimental design of the SELEX protocol and identifies sequence-structure motifs that show a signature of selection. Because of its unique approach, aptaTRACE can uncover motifs even when these are present in only a minuscule fraction of the pool. Due to these features, this method can help to reduce the number of selection cycles required to produce aptamers with the desired properties, thus reducing cost and time of this rather expensive procedure.

### Required Input Data
AptaTRACE takes as input the sequenced portion of each round of selection to be analyzed as computed by AptaPLEX (`-parse`) as well secondary structure information for each individual species in the pool. This structural information must be computed prior to running AptaTRACE. For this, the secondary structure prediction tool [CapR](https://github.com/fukunagatsu/CapR) has been ported to Java. In order to predict the secondary structure profiles, AptaSUITE is called with the following parameters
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
AptaTRACE is designed to identify k-mers with significant context shifting scores and to group these into meaningful motifs. AptaTRACE's outputs all results in the folder `results` which is created in the `Experiment.projectPath` directory as specified in the configuration file. For each identified cluster, AptaTRACE generates the following files:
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

#### aptatrace_K_clusX_pwm.txt
This file contains the PWM representing the motif. The first line is the header describing the content of each column. The first column contains the positions of the PWM whereas the remaining columns represent the order of the nucleotides in the file. The following lines contain the positions and the frequencies of the nucleotides as indicated in the header.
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

#### aptatrace_K_clusX_pwm.pdf
This file contains the sequence logo in PDF format corresponding to the aptatrace_K_clusX_pwm.txt described above. <br>
**Example (motif of length 6):**
<img src="https://www.ncbi.nlm.nih.gov/CBBresearch/Przytycka/software/aptatools/images/pwm.png" alt="PWM" style="width: 200px;"/>
