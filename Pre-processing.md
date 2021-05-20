# Pre-processing
This chapter concerns the retriving and pre-processing of the data intended to be used throughout the project.
All scripts ran using a specified amount of cores were run using the Snowy cluster on Uppmax.

## Retrieving Data

The first important step of the project was to set up links to all relevant data which the project needed. The data itself was stored externally to minimize the disk space taken and instead symbolic links were created. In total three sets of data was retrieved.

### WGS data 
Links to all WGS data were created using the following command:

`for i in /proj/g2021012/2_Eckalbar_2016/sel4/wgs_data/*`

`do`
       `ln -s $i /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/wgs_data/`
`done`

####  Trimmed RNA-seq data
Links to all trimmed RNA-seq data were created using the following command:
 
`for i in /proj/g2021012/2_Eckalbar_2016/sel4/rna_seq_data/trimmed/*`

`do`
        `ln -s $i /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_rna`
`done`

### Raw RNA-seq data
Finally some raw RNA-seq data was retrieved using the following command:
`ln -s /proj/g2021012/2_Eckalbar_2016/sel4/rna_seq_data/raw/* /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/rna_data/`

Note that no loop was used here since only a subset of the RNA-seq data were required for the trimming, since the rest were provided.

## RNA-trimming
Trimming of the RNA-seq data was done using the Trimmomatic software. One of the most important uses of the Trimmomatic software is to remove the Illumina adapters in the raw reads, it also trim the reads to a certain quality by cropping out parts that are under the specified quality threshold. It was run using 2 cores, and the following modules were loaded

`module load bioinfo-tools, trimmomatic`

The Trimmomatic software was then run using the following script:

`cd /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_data/`

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/snowy/trimmomatic-0.36.jar PE /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/rna_data/sel4_SRR1719266.1.fastq.gz \`
`/home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/raw_data/rna_data/sel4_SRR1719266.2.fastq.gz sel4_SRR1719266_1P.fq.gz sel4_SRR1719266_1U.fq.gz sel4_SRR1719266_2P.fq.gz sel4_SRR1719266_2U.fq.gz \`
`ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/snowy/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

Since the software was run using pair-ended reads, i.e. sel4_SRR1719266.1.fastq.gz and sel4_SRR1719266.2.fastq.gz, a total of four output files were also specified, the cd command was done to maneuver to the intended output location of the four files. The ILLUMINACLIP command specified the adapters to be removed by the software. LEADING and TRAILING specifies the quality threshold to cut of a base at the start and end of the reads. Sliding window specifies the number of bases the check the average quality over and also the quality threshold for the window, i.e. window size:quality threshold. MINLEN specifies the minimum length required for a read to be valid. 

## Quality control




