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
In order to test the quality of the assembled genome 
http://cab.cc.spbu.ru/quast/

We see that we have a very fragmented assembly since our N50 value is fairly low 1189 compared to the total length which is less than ideal