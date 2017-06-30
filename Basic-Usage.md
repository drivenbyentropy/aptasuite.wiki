AptaSUITE consists of a series of methods which can either be called individually or chained together to create data workflows. 

The basic call of AptaSUITE complies with the following pattern:

```bash
java -jar /path/to/aptacluster.jar -option1 [-option2] ... [-optionN] -config path/to/configuration/file
```

Currently, the following options are available:
```
 -cluster                                   Applies AptaCLUSTER to the
                                            dataset using the parameters
                                            as specified in the
                                            configuration file
 -config <path>                             Path to the configuration file
                                            for APTASuite
 -export <pool,cycles,clusters,structure>   Writes the specified <data> to
                                            file. Multiple arguments must
                                            be comma-separated with not
                                            spaces in between. Arguments:
                                            pool: every unique aptamer of
                                            the selection together with
                                            the counts of all selection
                                            cycles
                                            cycles: the aptamers sequences
                                            as present in the specified
                                            selection cycles. Each aptamer
                                            will be written to file as
                                            many times as its cardinality
                                            in the pool.
                                            clusters: Exports the clusters
                                            for the specified cycles
                                            sorted by cluster size
                                            structures: writes the
                                            structural data for the
                                            aptamer pool to file.
 -help                                      print this message
 -parse                                     Runs AptaPLEX and creates a 
                                            new aptamer pool and
                                            associated selection cycles
                                            according to the configuration
                                            file. Note, this option is
                                            mutually exclusive with
                                            -simulate.
 -simulate                                  Creates a new aptamer pool
                                            using AptaSIM according to the
                                            configuration file. Note, this
                                            option is mutually exclusive
                                            with -parse
 -structures                                Predicts the structural
                                            ensamble of all aptamers in
                                            the pool and stores them on
                                            disk
 -trace                                     Applies AptaTRACE to the
                                            dataset using the parameters
                                            as specified in the
                                            configuration file
```

For example, in order to import a SELEX experiment into AptaSUITE and export all unique species along with their corresponding counts in each selection cycle, AptaSUITE can be called as follows:
```
java -jar aptasuite.jar -parse -export pool -config path/to/configuration/file
```
