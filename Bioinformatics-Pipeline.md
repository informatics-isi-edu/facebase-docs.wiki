

Axel Visel's lab will process all chip-seq and rna-seq data in FaceBase through the ENCODE pipelines on dnaNExus.

**Currently:** Running a pilot project with sample data to get specific output and metadata needed.

## Minimum Metadata Requirements

### ChIP-Seq Minimum Requirements

|  **Information** | **Format** |
|  :------ | :------ |
|  Pair-end / Single end | PE/SE |
|  Histone / Transcription factor | Histone/TF |
|  Replicate grouping | Sample/Datasetnaming scheme that clearly identifies which replicates go together, e.g. “…_Rep1, …Rep2,etc” |
|  ChIP/ input grouping | Sample/Datasetnaming scheme that clearly identifies which input to use with whatChIPdataset. Needs some thought, since same input may be used for multipleChIPsamples |
|  Reference genome | e.g. mm10,hg19 |

### RNA-Seq Minimum Requirements

|  **Information** | **Format** |
|  :------ | :------ |
|  Pair-end / Single end | PE/SE |
|  Strandedness | Stranded / non-stranded (DON’Tneed to know priming method). Do we have small RNA data? If so, need to explore if there is a dedicated pipeline for that. |
|  Replicate grouping | Sample/Datasetnaming scheme that clearly identifies which replicates go together, e.g. “…_Rep1, …Rep2,etc” |
|  Reference genome | e.g. mm10,hg19 |
|  Reference gene set | e.g.RefSeq, UCSCKnownGenesetc. |

### Gene set and genome reference preferences by project:

|  **Project** | **Reference Gene Set** | **Reference Genome Version** | **Notes** |
|  ------ | ------ | ------ | ------ |
|  Jabs/Holmes/van Bakel | GENCODE release M15 (latest GENCODE reference release)<br/> | GRCm38 (mm10)<br/> |  |
|  Williams/Hooper/Jones | ensembl gene model<br/> | mm10 genome<br/> | But Jabs/Holmes/van Bakel preferences are fine |
|  Visel | GENCODE<br/> | mouse: mm10, human: hg19<br/><br/> |  |
|  Wysocka/Selleri | gencode24<br/> | GRCh38 aka hg38<br/> |  |
|  Yang | mouse: Gencode M10 and later (depends on the time when the data set was analyzed), human: Gencode 22 and later. <br/> | mouse: mm10, human: hg38<br/> |  |