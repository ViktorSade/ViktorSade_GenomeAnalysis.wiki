This section concerns the methodology behind assembling the wgs data as well as analysis of the assembled genome.

## Method
Genome assembly was done using 8 cores and 2 hours of runtime for a total of 16 core hours.
The following modules were loaded using the following command:

`module load bioinfo-tools`

`module load soapdenovo`

The genome assembly was done using the following command:

`/sw/apps/bioinfo/SOAPdenovo/2.04-r240/rackham/bin/SOAPdenovo-127mer all -s config_file -K 49 -R -o graph_prefix 1>ass.log 2>ass.err`

Where -s specifies the location of the configuration file for the assembly, details of which can be found under /code/ in the code section. -K specifies the Kmer size to be used. -R specifies to resolve repeats by reads. -o specifies the output prefix of all files. The 1 and 2 specifies log files which are useful when troubleshooting the code.

## Quality control
In order to test the quality of the assembled genome Quast was used. Since the resulting files to be used was less the 100 mb the online version could be used.
The file to be tested were retrieved using the following command:

`scp viktosd@rackham.uppmax.uu.se:/home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/wgs_assembly/graph_prefix.scafSeq ./`

The online version could then be used at the following link: http://cab.cc.spbu.ru/quast 
It was run by specifying eukaryotic and using the standard settings for the rest.

## Analysis
The results from quast can be seen in the report below. The software divided some sequences into a broken category based on the number of N's in the sequences, and puzzled those sequences together.
![](https://user-images.githubusercontent.com/61353300/119266538-7fc11100-bbeb-11eb-9880-ca2a5b940e56.PNG)

From the plot we see that we have the largest contig at a length of 18 003 bases. Together with the N50 value of 1119 which is the length where all contigs above this value can be used to make up 50 % of the entire assembly length. Now this value is comparatively low, which could mean that the assembly is somewhat fragmented, which could be of some concern for the use in further processes. This will be discussed further in the genome annotation section in the wiki.