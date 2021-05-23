The section will cover the aligning of the trimmed RNA-seq data to the assembled genome in order to produce SAM and BAM files to be used in the Annotation section of the process. 

## Method
The script was run using 2 cores on the Snowy cluster in Uppmax. The star software was used to perform the RNA alignment.

The following modules were loaded to run the software for all parts of the process:

`module load bioinfo-tools gcc star`

### Genome Index
The first step of the process is to create a genome index, which can then be used to do the actual aligning of the RNA-seq data. This was done using the following command:

`cd /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_rna`

`STAR -- runThreadN 2 --runMode genomeGenerate --genomeChrBinNbits 11 -- genomeSAindexNbases 13 --genomeDir /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/genome_index --genomeFastaFiles \`
`/home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/ref_assembly/sel4_NW_015503979.fna`

Here runThreadN is the amount of cores used, runMode specifies that genomGenerate is the mode that STAR is to be run in, -genomeChrbinNbits and genomeSAindexNbases can be tweaked to decrease ram use runtime. The output location for the genome index is specified using the genomeDir command. Finally the assembled genome to be used is specified with the genomeFastaFiles flag, note here that the genome used is a reference genome and not the one generated in the Genome assembly process. Which will be discussed further in the Annotation section.

### SAM files 
The following command was used to generate aligned SAM files for all the RNA-seq data. 

`for file in /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_rna/*`

`do`

`file_prefix=${file%%.trim*}`

`file_prefix_2=${file_prefix#*trimmed_rna/}`

`STAR -- runThreadN 2 --genomeDir /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/genome_index_reference --readFilesCommand gunzip -c \`
`--readFilesIn $file /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/2_P/$file_prefix_2.trim_2P.fastq.gz \`
 `--outFileNamePrefix /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/$file_prefix_2`

`done`

Here a loop is used to go through each of the read pairs, where read 1 can be found in the trimmed_rna folder and read 2 can be found in the 2_P folder. Using the loop gives the absolute path to read 1, which can then be used to cut out and identify the corresponding 2 read in the 2_P folder. Here we also use the readFilesCommand flag to unzip the RNA-seq files before running. outFileNamePrefix is also used to specify the output of the SAM files. It is important that for the loop to work, the paired reads need to have a matching identifier in the name.

### BAM files
The BAM files could also be generated in a similar manner to the SAM files using the following command:
`for file in /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/trimmed_rna/*`

`do`

`file_prefix=${file%%.trim*}`

`file_prefix_2=${file_prefix#*trimmed_rna/}`

`STAR -- runThreadN 2 --genomeDir /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/genome_index_reference --readFilesCommand gunzip -c \`
`--readFilesIn $file /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/2_P/$file_prefix_2.trim_2P.fastq.gz \`
 `--outFileNamePrefix /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/$file_prefix_2 \`
` --outSAMtype BAM SortedByCoordinate --outFileNamePrefix /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/bamfiles/$file_prefix_2`

`done`

The only difference to the SAM command in terms of flag is the --outSAMtype BAM SortedByCoordinate, this tells STAR to output the files in a BAM format where the RNA is sorted by the coordinates, rather then the name which is the standard output.
