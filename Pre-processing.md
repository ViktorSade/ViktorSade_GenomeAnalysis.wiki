# Pre-processing
This chapter concerns the retriving and pre-processing of the data intended to be used throughout the project.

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
