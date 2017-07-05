AptaSUITE implements a Java version of AptaCluster which allows for an efficient clustering of whole HT-SELEX aptamer pools; a task that could not be accomplished with traditional clustering algorithms due to the enormous size of such datasets. 

Our approach is centered around a randomized dimensionality reduction technique, known as locality-sensitive hashing (LSH). By first representing aptamers as non-redundant species and their corresponding frequency counts, we then apply a user-defined number of randomized locality-sensitive hash functions to the data set in order to distinguish sequence pairs that are potentially similar from those that are, with very high probability, not similar. Each function operates by selecting a small number of nucleotide positions from each aptamer and treats the substring, resulting from the concatenation of these bases, as input for the hashing procedure. Hence, aptamers with highly similar primary structure are likely to fall into the same group whereas dissimilar sequences rarely produce identical hash values. In the third step, the actual clustering step, we compute precise sequence distances between aptamers of identical hash value, while the distances between the aptamers never encountered in the same group are set to infinity.

Assuming that data was previously imported (or simulated), AptaCluster can be called with the following command within AptaSUITE:
```
java -jar aptasuite.jar -cluster -config /path/to/configuration/file 
```

### Mandatory Configuration File Parameters
The minimal information required for AptaCLUSTER to run is the randomized region size of the aptamers to be clustered as well as the locality sensitive hashing dimension defining the whithin-cluster similarity. 
```
# Defines the aptamers to be clustered. All species in the database which differ in size 
# from the specified value will be ignored from the clustering process.
Aptacluster.RandomizedRegionSize = 40

# The size of the locality sensitive hash dimension. It defines how many indices from the 
# randomized region will be sampled during the process. Must be smaller or equal to 
# Aptacluster.RandomizedRegionSize
Aptacluster.LSHDimension = 30
```
