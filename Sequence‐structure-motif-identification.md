AptaSUITE includes AptaTRACE, a novel approach for the identification of sequence-structure binding motifs in HT-SELEX derived aptamers. Our approach leverages the experimental design of the SELEX protocol and identifies sequence-structure motifs that show a signature of selection. Because of its unique approach, aptaTRACE can uncover motifs even when these are present in only a minuscule fraction of the pool. Due to these features, this method can help to reduce the number of selection cycles required to produce aptamers with the desired properties, thus reducing cost and time of this rather expensive procedure.

### Required Input data
AptaTRACE takes as input the sequenced portion of each round of selection to be analyzed as computed by AptaPLEX (`-parse`) as well secondary structure information for each individual species in the pool. This structural information must be computed prior to running AptaTRACE. In order to do so, AptaSUITE is called with the following parameters
```
java -jar aptasuite.jar -predict -config /path/to/configuration/file 
```