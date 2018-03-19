## Aim

Provide a common bioinformatics pipeline for RNA-Seq and ChiP-Seq data that will allow for cross-comparison of and integration with datasets across spokes.

## Team

Visel Lab: Axel Visel, Matt Blow, Diane Dickel, Remo Monti, Iros Barozzi, Cailyn Spurrell, 
Hub: Rob Schuler, Alejandro Bugocov, Paul Thomas, Huaiyu Mi, Carl Kesselman, Cris Williams

Axel Visel's lab will process all chip-seq and rna-seq data in FaceBase through the ENCODE pipelines on dnaNExus.

**Currently:** Getting ready to run first true test week of 3/19/18.

## Minimum Metadata Requirements

### ChIP-Seq Minimum Requirements

|  **Information** | **Format** |
|  :------ | :------ |
|  Pair-end / Single end | PE/SE |
|  Histone / Transcription factor | Histone/TF |
|  Replicate grouping | Sample/Datasetnaming scheme that clearly identifies which replicates go together, e.g. “…_Rep1, …Rep2,etc” |
|  ChIP/ input grouping | Sample/Datasetnaming scheme that clearly identifies which input to use with whatChIPdataset. Needs some thought, since same input may be used for multipleChIPsamples |
|  Reference genome | Mouse: mm10 Human: hg19 (then perform liftover in parallel to hg38) |

### RNA-Seq Minimum Requirements

|  **Information** | **Format** |
|  :------ | :------ |
|  Pair-end / Single end | PE/SE |
|  Strandedness | Stranded / non-stranded (DON’Tneed to know priming method). Do we have small RNA data? If so, need to explore if there is a dedicated pipeline for that. |
|  Replicate grouping | Sample/Datasetnaming scheme that clearly identifies which replicates go together, e.g. “…_Rep1, …Rep2,etc” |
|  Reference genome | Mouse: mm10 Human: hg19 (then perform liftover in parallel to hg38) |
|  Reference gene set | Latest GENCODE reference release |

### Processing files estimate (from July 2017)

Processing needs:

RNA-Seq
* 344 published
* 184 pending
* Total: 528

ChiP-Seq
* 40 published
* 90 pending
* Total: 130

Another view of the files estimate by project:

|  **Project** | **Sequencing** | **Published** | **Pending** |
|  :------ | :------ |  :------ | :------ |
|   |  |  |  |
