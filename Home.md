## **Welcome to the ST-thesis-log wiki!**

I am working on my Bachelor's thesis whose main topic is spatially resolved transcriptomics in brain tissue. 

### About spatial trascriptomics
Spatial transcriptomics (ST) is an emerging field of molecular biology that focuses on mapping the spatial localization of RNA transcripts within tissues or biological samples.
ST analyses are performed using advanced imaging techniques, fluorescence microscopy and spatial sequencing of RNA transcripts (spRNA-seq) which allow identification of the position of transcripts within a cell or tissue while maintaining the spatial integrity of the biological sample. 
ST has the potential to provide detailed information about the biology, organization and intercellular communication of cells and tissues and can be used in a wide range of biomedical applications, including the study of disease, cell development and differentiation, immunology, neuroscience and pharmacology.

### Differential gene expression
Differential gene expression (DE) refers to the variation in the expression level of a gene between two or more conditions or groups of samples. This variation in the amount of RNA transcripts can be caused by several factors, including physiological changes, diseases or drug treatments. DE analysis can also be performed with spRNAseq data, in addition with spRNAseq it is possible to search for genes that exhibit spatial expression patterns, which are known as spatially variable genes (SVGs).

### Our analysis
Our work consists in searching for a specific category of SVGs i.e., genes whose expression changes in function of distance from an injection site of a foreign substance or drug. This allows for ED analysis even in the absence of other conditions, such as an untreated sample, assuming that from a biological point of view the injection of a foreign substance will cause a distance-dependent effect on gene expression in the tissue. However, tissues with complex architectures such as nervous ones will exhibit genes with ED spatial patterns due to the tissue's own structural and cellular difference rather than induced by a foreign substance. Therefore, we made a correction to the gene expression data by considering anatomical clusters as a batch effect to be removed.

{Work in progress}
