Apart from AptaTRACE, which exports data directly each time it is executed, AptaSUITE offers a rich array of export options in order to write the processed data to file in various formats. Currently, exporting the pool (i.e. all unique aptamers encountered during the SELEX procedure), the individual selection cycles (all aptamers which where sequenced for a particular round), the structure information for each aptamer, as well as the clusters as computed by AptaCLUSTER can be exported. 

In order to export all of these data, AptaSUITE can be called as follows (note that there must not be any spaces between the comma separated list):
```
java -jar aptasuite.jar -export pool,cycles,structures,clusters -config /path/to/configuration/file 
```
AptaSUITE support exporting any combination of options. For example, to export only the pool and structure information, the program is called as follows:
```
java -jar aptasuite.jar -export pool,structures -config /path/to/configuration/file 
```

### Mandatory Configuration File Parameters
When calling the `-export` option with the `cycles` or `clusters` parameter, by default, all selection cycles as specified by the `SelectionCycle.name` entries are exported to disk. This behavior can be controlled with the following configuration option
```bash
# Comma separated, specifies the selection rounds to be exported. The cycle 
# identifiers must coincide with the names chosen in SelectionCycle.name
Export.Cycles = Round0, Round5, Round8
```
Furthermore, when exporting the clusters, the smallest amount of members a cluster should contain in order to be exported can also be specified
```bash
# The smallest amount of members a cluster should contain in order to be exported
Export.MinimalClusterSize = 1 
```


### Default Parameters
By default, all exported data will be written to disk in fastq format (where applicable), including the primer regions, and in gzip compressed form. These default options can be changed with the following parameters
```bash
# Whether the resulting files should be gzip compressed or not
Export.compress = true 

# The output format for nucleotide data [fastq, fasta, raw]
Export.SequenceFormat = fastq 

# If false, the 5' and 3' primers will not be exported
Export.IncludePrimerRegions = true 
```

***
In what follows, the exact formats in which the individual options are exported will be explained in detail
### Exporting the Pool
When AptaSUITE is called with the `-export pool` option, every unique species of the selection will be exported together the occurence TODO ADD  ("Export.PoolCardinalityFormat", "frequencies") OPTION to page