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