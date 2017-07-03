When sequencing aptamers from HT-SELEX experiments, individual selection cycles are typically sequenced together via a technique known as multiplexing. Multiplexing involves extending aptamers from each round of selection with a unique barcode, a known sequence of typically 5-10 nt in length. The aptamers of the individual selection cycles are consequently mixed and sequenced together and separated (demultiplexed) downstream using computational tools. While a number of general-purpose demultiplexing software exists, non of these takes the specific properties and structure of aptamers into account. For instance, aptamers are usually composed of a randomized region of predefined length and flanked by primer sites required during the amplification stages of SELEX. Furthermore, depending on the read length used during sequencing, the aptamers might be smaller and the reads hence contain additional nucleotides after the 3' primer which are required to be removed prior to analysing the data. 

AptaSUITE utilizes [AptaPLEX](https://www.ncbi.nlm.nih.gov/pubmed/27080809), an efficient and multithreaded demultiplexer that is specifically designed for HT-SELEX data, taking the unique properties of aptamers into account. Given the data (single end and paired-end is supported) from an HT-SELEX experiment in fastq format, AptaPLEX is capable of partitioning the reads into the individual selection cycles based on the barcodes used during sequencing. Simultaneously, AptaPLEX identifies the 5' primer and the 3' primer in each read and removes any additional nucleotides on either side that do not belong to the original aptamer. AptaPLEX is capable of fuzzy matching for both, the barcode and primers, allowing for a user-specified number of mismatches between the best match of the read and barcode/primers. Additionally, for paired-end data, AptaPLEX automatically corrects mismatches between forward and reverse reads up to a user-defined threshold. AptaPLEX automatically handles gzip compressed files and makes use of all available processing resources via its multi-threaded design while minimizing memory usage.

AptaPLEX can be called with the following command within AptaSUITE:
```
java -jar aptasuite.jar -parse -config /path/to/configuration/file
```

### Input Data
AptaPLEX takes as input the sequencing data of one HT-SELEX experiment in fastq, fasta or raw (one line per sequence) format. It supports both, single-end and paired-end data in either uncompressed or gzipped form. The reads in these files are expected to contain a barcode followed by a 5' primer, the randomized region, and the 3' primer. In other words, the assembled read should have the following format,
```
N(A)-BARCODE-N(B)-PRIMER5-N(C)-PRIMER3-N(D)
```
where N(A),N(B),N(C), and N(D) can be an arbitrary nucleotide sequence of any length (including 0).

### Mandatory Configuration File Parameters
