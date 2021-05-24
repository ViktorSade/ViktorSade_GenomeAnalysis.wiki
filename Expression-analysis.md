This section will cover the expression analysis and, combined with the results of the functional annotation, biological interpretation of the results. Note that the method of this section is primarily performed in R as opposed to through batch scripts. In this section, it was decided that 4 particular samples were to be examined in the expression analysis. All 4 replicates are from the CS17 development stage, 2 of the replicates are from the forelimb and 2 from the hindlimb. This was done to limit the scope of the final analysis.

## Method
### Read count
In order to perform a expression analysis, a read count is required, this is when we count the amount of reads that map to a certain feature based on the gff file from the structural annotation and a aligned SAM file. This was done using htseq-count, with the following commands:

`module load bioinfo-tools, htseq`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/sel4_SRR1719208Aligned.out.sam /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/code/extracted.gff > /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/expression_data/sel4_SRR1719208_CS17_Forelimb`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/sel4_SRR1719209Aligned.out.sam /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/code/extracted.gff > /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/expression_data/sel4_SRR1719209_CS17_Forelimb`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/sel4_SRR1719213Aligned.out.sam /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/code/extracted.gff > /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/expression_data/sel4_SRR1719213_CS17_Hindlimb`

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/samfiles/sel4_SRR1719241Aligned.out.sam /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/code/extracted.gff > /home/viktosd/Genome_Analysis/ViktorSade_GenomeAnalysis/data/expression_data/sel4_SRR1719241_CS17_Hindlimb`

Here the --idattr flag specifies some identifying attribute for the features, in this case the "gene" is the identifying attribute, based on the gff file. For each sample the extracted.gff file is specified in the same way. The SAM file corresponding to the correct replicate was specified for each sample. The results were then piped to a corresponding outfile.

### Differential Expression analysis
Before the expression analysis was performed the htseq-count files were place in a sub directory of the intended working directory of Rstudio. 

The expression analysis could then be performed using the Deseq library within Rstudio: 

`directory <- "C:/Users/vikto/Documents/GenomeAnalysis/expression_analysis/HtSeq/"`
Which specifies the directory of the htseq-count files.

`sampleFiles <- list.files(directory)`
Creates a list of the files in the directory.

`conditions <- c("Forelimb","Forelimb","Hindlimb","Hindlimb")`
Specifies a label for each sample, which will be the basis for differentiating the data.

`sampleTable <- data.frame(sampleName = sampleFiles, fileName = sampleFiles, condition = conditions)`

`sampleTable$condition <- factor(sampleTable$condition)` 
Prepares the table for the data processing and specifies the factor levels to be based on condition.

`library(DESeq2)` Load the DEseq2 library.

`ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = directory, design = ~ condition)`
Prepares the dataset which the analysis will be performed on.

`dds <- DESeq(ddsHTSeq)` 
Performs the actual differential expression analysis, this is where the htseq-count data is actually processed. 

`res <- results(dds)` Generates a result table from the analysis, here all 101 genes from the htseq-count and important numbers are summarized, such as pvalue and log2 fold change for hindlimb versus forelimb (figure 1).

`p_value_subset <- subset(res,pvalue<0.05)`
Selects the subset of genes that have a pvalue of significance, that is a pvalue smaller than 0.05.

`names <- p_value_subset@rownames`
Selects the names of all genes with a significant pvalue.

`library(pheatmap)`
Loads the heatmap plotting library.

`dds_reg <- rlog(dds)`
Regularizes the data to a scale which make the heatmap more distinguishable.

`pheatmap(assay(dds[names]),scale = 'row')`
Creates a heatmap of the genes with a significant pvalue. A total of four genes are expressed where the color shows if they are up-regulated (red) or down-regulated (blue) (figure 2).

![](https://user-images.githubusercontent.com/61353300/119348489-3a5d1c00-bc9d-11eb-995e-058300298ae9.PNG)

Figure 1. Shows a snapshot of the results from the differential expression analysis, all 101 genes are summarized with log2foldchange for hindlimb vs forelimb as well as pvalue and other parameters.

![](https://user-images.githubusercontent.com/61353300/119349129-13531a00-bc9e-11eb-8340-610844d2ef12.PNG)

Figure 2. Shows a heatmap of the 4 genes/features with a pvalue smaller than 0.05. The color scale specifies up- or down-regulation with red being up and blue being down. 

### PCA
In order to further visualize the difference between the the forelimb and the hindlimb a principal component analysis was also performed. This was also done in Rstudio using the same library as the differential expression analysis. As a direct continuation on the script the PCA could be performed using the following commands:

`vsd <- varianceStabilizingTransformation(dds, blind=FALSE)`
Transforms the data.

`plotPCA(vsd)`
Creates the PCA plot (figure 3).

![](https://user-images.githubusercontent.com/61353300/119350042-24e8f180-bc9f-11eb-8615-cbf8f0a5a417.PNG)

Figure 3. Shows PCA plot where the red dots represent the two forelimb replicates and the blue dots represent the two hindlimb replicates. 

## Analysis and biological interpretation

From figure 1 we can see that a total of four genes are found to have a p-value of significance. It is hard to say whether or not this is a good result, the paper finds many genes that are of interest, however this project only examined a smaller subset of the data.

When it comes to those four genes two of them have interesting names. The LOC name signifies that the gene is of a uncertain function, therefore it is hard based on the current analysis to state any function they might have, further studies would be required to analysis these sequences. Since they have uncertain function they do not show up in the functional annotation (see analyses/3_Annotation/Functional_annotation.xlsx) either.  

The other two genes are of more interest, we have TBX4 which is up-regulated in the hindlimb compared to the forelimb, and TBX2 which is down-regulated in the hindlimb compared to the forelimb, according to the heatmap (figure 1). We can see (figure 4) that both genes have a very low e-value, this means that the chance of randomly finding the corresponding sequence is very low, meaning it is a significant hit. Based on the description (figure 4) we can see that both genes are Tbox transcription factors. Based on the GO terms associated with TBX2, we can see that it is related to negative regulation of transcription by RNA polymerase II (GO:0000122). For TBX4 we can see that it is associated with DNA-binding transcription factor activity, RNA polymerase II-specific (GO:0000981).

One of the main goals of the project was to replicate results from the paper, based on the results that the papers present we can't say much about TBX2 since they do not mention it, altough the TBX group is mentioned. However, when it comes to TBX4 they analysed it as being involved in DNA binding and transcriptional regulation which is consistent with the results of the project. 

From the PCA plot (figure 3) we can see that hindlimb and forelimb are quite distinguishable, the analysis is however on a quit small subset of data and is thus more spread out compared to that of the paper. 

Overall the project had some difficulties and it would have been preferable to use the data produced during the project to also produce the end result. However, the end result was still somewhat successful so it should not be regarded as a complete failure since the overall goal was to reproduce the results with a focus on bioinformatics, which is something that still was achieved.

![](https://user-images.githubusercontent.com/61353300/119353844-acd0fa80-bca3-11eb-8115-3925a17693e0.PNG)
Figure 4. Shows a snapshot of the functional annotation for the TBX2 and TBX4 gene. With the e-value in the 2nd column.