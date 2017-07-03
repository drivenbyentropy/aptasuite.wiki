Since AptaSUITE comprises a collection of tools, passing all relevant configuration parameters over the command line would be very time consuming and ineffective. Hence, a central configuration files together with sensible default values where applicable is used and passed to AptaSUITE with each call. In the following the general architecture of the file is discussed, as well as a list of default parameters providing a basic configuration for AptaSUITE. Additional required parameters for each subroutine are discussed in their corresponding sections of the manual.

Each parameter in the file takes the shape of 
```bash
# Optional comment
Category.property = value
```

A minimal configuration file must contain at least a description of the SELEX experiment to be processed. This includes a name for the experiment (e.g. the target it was selected against), a short description of the experiment, a project path which will be used to store all data in, and the primer sequences used for the amplification stages of the protocol.
```bash
# Experiment configuration
Experiment.name = "AptaTRACE"
Experiment.description = "A short description on the selection details"
# on windows use C:/path/to/project/folder 
Experiment.projectPath = /path/to/project/folder 

Experiment.primer5 = GGGAGGACGATGCGG
# OPTIONAL, only specify if the 3' primer was part of the sequenced data
# if not specified, we need Experiment.randomizedRegionSize
Experiment.primer3 = CAGACGACTCGCCCGA
# Experiment.randomizedRegionSize = 40
```


