# FaceBase Hub pipeline v1.0

## Aim

Provide a common bioinformatics pipeline for RNA-Seq and ChiP-Seq data that will allow for cross-comparison of and integration with datasets across spokes.

## Team

* Hub: Rob Schuler, Alejandro Bugocov, Paul Thomas, Huaiyu Mi, Carl Kesselman, Cris Williams
  - Responsible for FaceBase 2 Hub data model, data exchange format, data export/import tools, data curation and quality control of dataset submissions.
* Visel Lab: Axel Visel, Matt Blow, Diane Dickel, Remo Monti, Iros Barozzi, Cailyn Spurrell
  - Responsible for establishing the FaceBase 2 Bioinformatics pipeline using ENCODE Uniform Processing Pipelines on the DNAnexus cloud hosted service and for operation the pipeline to (re)process FaceBase 2 RNA-Seq and ChIP-Seq datasets.

## Workflows and Reference Data

This pipeline adopts (without modification) the ENCODE Uniform Processing Pipelines on the DNAnexus cloud hosted service. The workflows and reference data may be found on DNAnexus.

### DNAnexus Workflows

* ENCODE Uniform Processing Pipeline - RNA-seq
* ENCODE Uniform Processing Pipeline - ChIP-seq2

### DNAnexus Reference Data

* ENCODE Uniform Processing Pipeline - mm10
* ENCODE Uniform Processing Pipeline - hg19

## Metadata Requirements

Along with the raw sequencing data (fastq files), the following metadata are required as input for executing the workflows.

### RNA-Seq Metadata Requirements

For RNA-Seq data processing the following metadata are required.

|  **Field** | **Description** |
|  :------ | :------ |
|  Experiment | Experiment (identified by RID) to which the replicate and therefore the data belong. |
|  Replicate | Replicate (identified by RID) to which the sequencing file belongs. |
|  Species | Mus musculus / Homo sapiens |
|  Paired | Pair-end / Single end |
|  Strandedness | Stranded / Non-stranded |

### ChIP-Seq Metadata Requirements

For ChIP-Seq data processing the following metadata are required.

|  **Field** | **Description** |
|  :------ | :------ |
|  Experiment | Experiment (identified by RID) to which the replicate and therefore the data belong. |
|  Replicate | Replicate (identified by RID) to which the sequencing file belongs. |
|  Species | Mus musculus / Homo sapiens |
|  Paired | Pair-end / Single end |
|  Target | Control / Histone / Transcription factor |
|  Control | If the target is not `Control` then an experiment record id (RID) is used here to reference the control data to be used by the workflow. |

### Reference Metadata

The following metadata are built into the management scripts and therefore do not need to be provided from the FaceBase data catalog.

|  **Field** | **Description** |
|  :------ | :------ |
|  Reference genome | Mouse: mm10 Human: hg19 (then perform liftover in parallel to hg38) |
|  Reference gene set | Latest ENCODE reference release |

## Pipeline Management

While the workflows and reference data are used without modification, the FaceBase Hub uses additional scripts to manage the process of extraction, job submission, and publication of results. These scripts are versioned in the FaceBase repository: https://github.com/informatics-isi-edu/facebase-dnanexus (private).

## Processed files estimate (from July 2017)

The pipeline was used to process approximately 528 RNA-Seq experiments and 130 ChIP-Seq experiments.
