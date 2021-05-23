This section will examine the quality of the data from the collection and pre-processing. Both RNA-seq data and WGS data will be controlled.

## Methods
### FastQC
The software used to perform the quality control of all data was FastQC which gives an overview of areas which might be a problem later in the process. Such metrics are "Per base sequence quality", "Per sequence quality score and "Adapter content".

FastQC was run on uppmax using 1 core.
The following modules were loaded:

`module load bioinfo-tools, FastQC`

The command was then run on both the raw and trimmed data with the -o flag to specify the output directory:

`fastqc -o /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/analyses/1_preprocessing/fastqc_rna_raw/ /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/rna_data/*`

`fastqc -o /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/analyses/1_preprocessing/fastqc_rna_trimmed/ /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_data/*`

FastQC was also performed on the retrieved WGS-data:

`fastqc -o /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/analyses/1_preprocessing/fastqc_wgs/ /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/wgs_data/*`

### MultiQC
Since the WGS-data consists of 24 sequence files, it was useful to summarize them to get a better overview of the sequence quality. This could be done by using MultiQC, which can take multiple FastQC analyses and compiles them into a single html report.

This was done by running the following commands inside the directory containing the FastQC files:

`module load bioinfo-tools, MultiQC`

`multiqc . -d -s`

Where the -d is used to prevent overwriting of reads of the same sample i.e. read 2 overwriting read 1. -s is used to specify the use of full names to avoid name cleaning which might also overwrite samples.

## Raw RNA-seq data analysis
For both read 1 and 2 we see some similar scores when it comes to Per base sequence quality as well as Per sequence quality score (figure 1, 2).
![](https://user-images.githubusercontent.com/61353300/119230050-e3c7d480-bb1a-11eb-9f79-7ac48e1b9a7d.png)
Figure 1. Shows the Per base sequence quality for read 1. With a similar result for read 2.

![](https://user-images.githubusercontent.com/61353300/119230053-e62a2e80-bb1a-11eb-94e6-ca7dbf87005c.png)
Figure 2. Shows the Per sequence quality scores for read 1. With a similar result for read 2.

For both reads however, we some warnings as well. Both read 1 and 2 warns about the sequence duplication level (figure 3, 4), the values indicate the amount of sequence remaining if we were to remove the duplicated sequences. It could be an indication of some sort enrichment bias which could mean that the samples have been over sequenced.

![](https://user-images.githubusercontent.com/61353300/119230067-ed513c80-bb1a-11eb-84e8-32fd9388175b.png)
Figure 3. Shows the Sequence duplication level for read one, where the x-axis indicates the number of duplicates. 

![](https://user-images.githubusercontent.com/61353300/119230073-f510e100-bb1a-11eb-9f36-4aa9bf983707.png)
Figure 4. Shows the Sequence duplication level for read one, where the x-axis indicates the number of duplicates. 

For read 1 we can also see an error with the Per base sequence content (figure 5), this is not necessarily a problem, from the FastQC documentation some libraries produce such a bias in the beginning of the reads i.e. the bias is by design.

![](https://user-images.githubusercontent.com/61353300/119231047-2c818c80-bb1f-11eb-8303-e74a4deee051.png)
Figure 5. Shows the Per base sequence content of read 1. Were we can see some discrepancies in the beginning of the reads.

For read 2 we can also see and error with Overrepresented sequences (figure 6). As can be seen in the figure however, it is the poly-t sequence that is the primary cause of the issue, this is not necessarily an issue with the data, since it is typical for mRNA to have a poly-A tail, the poly-T tail is then the corresponding cDNA that resulted from the library creation.

![](https://user-images.githubusercontent.com/61353300/119230071-f2ae8700-bb1a-11eb-8802-96a7ff42499e.png)
Figure 6. Shows the Overrepresented sequences of read 2. Where a poly-T tail seems to be the main cause of the warning.

There was also a stranger result from FastQC for both reads in regards to adapter content, we would expect to see some adapter content from the library creation (figure 7, 8). However, neither read indicated any adapters, this could mean that the software is looking for the wrong adapters and thus would only register the adapters as part of the sequence, although this is unlikely since an Illumina library was used. It could also mean that the adapters have already been removed, which would be unexpected since the RNA-seq data is in a raw format. Regardless it should not cause any major issues further on in the process.

![](https://user-images.githubusercontent.com/61353300/119230075-f7733b00-bb1a-11eb-929e-a56f837129b4.png)
Figure 7. Shows the adapter based on different libraries for read 1. 

![](https://user-images.githubusercontent.com/61353300/119230077-f9d59500-bb1a-11eb-958b-4cb4e20f4acc.png)
Figure 8. Shows the adapter based on different libraries for read 2. 


## Trimmed RNA-seq data analysis
Since Trimmomatic is used to remove adapters, low quality bases and sequences with a low average quality, we would not expect to see any changes to the sequence duplication levels as well as the per base sequence content (figure 9, 10). In terms of the base and sequence quality we would only expect very small differences since the raw RNA-seq data was already of good quality (figure 1, 2) which is also something we see here (figure 11, 12). Since adapter content was reported as zero in the raw data we would also expect to see no difference in the trimmed data. The only area where we would expect to see some change is in read 2 with the overrepresented sequences, here we can clearly see that the poly-T tail has been trimmed down for read 2 (figure 13).

![](https://user-images.githubusercontent.com/61353300/119257098-1548aa80-bbc4-11eb-8d37-9f6d71b8714e.png)
Figure 9. Shows the sequence duplication levels for the paired read 1 (1P) trim.

![](https://user-images.githubusercontent.com/61353300/119257167-65277180-bbc4-11eb-85f4-d7a4191ad0a9.png)
Figure 10. Shows the per base sequence content for the paired read 1 (1P) trim.

![](https://user-images.githubusercontent.com/61353300/119257143-44f7b280-bbc4-11eb-8ba9-bd7c512a9db6.png)
Figure 11. Shows the per base sequence quality for the paired read 1 (1P) trim. With a similar result for the paired read 2 (2P) trim. 

![](https://user-images.githubusercontent.com/61353300/119257204-89834e00-bbc4-11eb-8ed6-f2550d1a35c7.png)
Figure 12. Shows the per sequence quality score for the paired read 1 (1P) trim. With a similar result for the paired read 2 (2P) trim. 

![](https://user-images.githubusercontent.com/61353300/119257241-a7e94980-bbc4-11eb-99e4-5679d07d15d8.png)
Figure 13. Shows the Overrepresented sequences for the paired read 2 (2P) trim. Here we can see that the poly-T tail has much lower representation compared to that of figure 6.


### Conclusion RNA-seq
Since no adapter content was reported in neither the raw or trimmed RNA-seq data, together with the fact the the quality was at good levels to begin with it seems the trimming filed little function other than removing some overrepresented sequences.

## WGS data analysis
From the MultiQC compiling we get a summary of the quality of the wgs data (figure 14), which shows that the over all sequence quality is good. We can however see that there is some warnings primarily when it comes to the per sequence GC content. We can see a spike in the distributions (figure 15) which could indicate a problem with the library used and could be related to some contaminant such as adapter dimers. We also see some warnings around the sequence length distribution but this is something we can disregard since we know that the sequences have varying lengths.

![](https://user-images.githubusercontent.com/61353300/119258480-0bc24100-bbca-11eb-93b3-7c7a65dcf0bc.png)
Figure 14. Shows a summary of the FastQC report of all WGS samples. Here we can see an overall good results with some warnings around GC content, sequence length distribution and sequence duplication level.

![](https://user-images.githubusercontent.com/61353300/119258477-0664f680-bbca-11eb-84f4-86ef6faca9ff.png)
Figure 15. Shows the per sequence GC content of all wgs samples. Where we see a clear spike around the 25 % mark that could indicate some sort of contamination. 

### Summary of WGS data
Overall the sequences seem to be of a reasonable quality and should be usable for further analysis.
