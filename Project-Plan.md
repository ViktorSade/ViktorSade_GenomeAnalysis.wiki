# Project Plan - Genome Analysis 1MB462 - Paper 2
### Author: Viktor Säde

## Overview
The aim of this project is to attempt to replicate the results of the paper "Transcriptomic and epigenomic characterization of the developing bat wing", with a focus on the bio-informatics methods used by the paper. This project will use a subset of the data set of the paper and try to reproduce at least parts of the results. With a main focus on discovering what genes are deferentially expressed between the hindlimb and forelimb of the bat genome subset.


## Analysis
The workflow of the project can be followed in figure 1. The workflow can be divided into 4 main parts. 1 - pre-processing, which includes quality control of both WGS and RNA-seq data using FastQC and trimming using Trimmomatic. 2 - genome assembly, which includes aligning the trimmed WGS using SOAPdenovo as well as aligning the trimmed RNA. The assembled genome will also be controlled for quality using MUMerplot. 3 - Genome annotation, a functional and structural genome annotation will be done using BRAKER with the BAM files from the RNA alignment as well as the contigs from the genome assembly. 4 - Expression analysis, which will use the SAM files from the RNA alignment and the feature file from the genome annotation. 5 - further analysis, additional analysis will also be done, which include transcriptome assembly and test of heterozygosity for additional anaylsis of the bat genome.

![](https://user-images.githubusercontent.com/61353300/114860183-f77d6e00-9deb-11eb-8288-edac3c49421b.png)

Figure 1. Shows the overall workflow of the genome analysis with each important part in bold letters with the corresponding software used below. Also shows the input and expected output for each work part.
### Bottlenecks
There are not any major runtime bottlenecks in the analysis, however some key moments take a couple of hours to run which could become bottlenecks if they require multiple runs. These include:
* Genome assembly, using SOAPdenovo, runtime ~ 1.5 hours.
* Genome annotation, using BRAKER, runtime ~ can vary
in addition to this some analysis such as heterozygosity might take 1.5 hours as well, however, since it is not a key moment of the process (figure 1) it is not necessarily considered as a bottleneck.


## Time planning
The project will have three overall deadlines:
* 15/4 - 2021: Finish Genome Assembly
* 29/4 - 2021: Finnish Genome Annotation
* 4/5 - 2021: Finnish Expression Analysis

## Data
There will be two types of data used in the project rna-seq and wgs data. Both datasets are significant in size and will thus only be referenced and stored externally at uppmax. 

## Data Organization
The data will be organized into three folders:
* Output, which contains all outputs from the steps in the work process.
* Code, which contains all code used to run each step of the process.
* Data, which contains all data/links to the relevant data used in the process.
Furthermore all files will be organized in sub-folders based on the process the file pertains to i.e. 01 - pre-processing, 02 - genome assembly etc.