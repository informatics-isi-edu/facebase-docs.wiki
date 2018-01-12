Welcome to the [FaceBase](www.facebase.org) data curation wiki. This is the home for documentation of the tools and procedures for data submission and curation on FaceBase.

## Issue Tracker

See this [Issue Tracker](https://github.com/informatics-isi-edu/facebase-curation/issues) for reporting and tracking issues that are the responsibility of the FaceBase Hub.

## Contact Us

For issues or questions, please contact [FaceBase Help](mailto:help@facebase.org).

## Data Submission Overview

FaceBase uses a self-serve process for data submission.

### Who can submit data?

Currently, FaceBase accepts data from a limited set of data producers, often referred to as our "Spoke" projects. We do occasionally receive approval from our Program Managers to accept other data, typically from NIDCR funded projects. If you would like to find out if FaceBase could host your data, please contact [FaceBase Help](mailto:help@facebase.org).

### Supported experiment types

FaceBase data should be the product of or useful for craniofacial research. [See the FaceBase site for the listing of currently supported experiment types.](https://www.facebase.org/data/recordset/#1/isa:experiment_type@sort(term))

### Data model

If you are submitting data to FaceBase, we recommend that you begin by reviewing our data model.

[[images/facebase-erd-small.jpeg]]

Key concepts and relationships:

- Project: represents a research project (e.g., a Spoke project, R01 investigation, etc.)
- Person: a directory of persons (name, email, etc.)
  - a person is related to the project as an investigator or a member
- Dataset: represents a unit of data collected and submitted to the FaceBase site. Typically, a dataset represents a whole or a logical unit of an investigation (i.e., a study within an overall investigation/project).
- Sample: represents the biosample used in an study. There may be many samples in a dataset.
- Assay: represents a general bioinformatics assay (sometimes called an analyte assay). It is intended to broadly cover RNA-seq, ChIP-seq, Microarray, and other closely related assay types. There may be many assays per sample.
- Enhancer (Assay): represents an enhancer reporter assay.
- Imaging (Assay): represents imaging assays, including CT and microscopy.
- Clinical (Assay): represents clinical assays.

Files in FaceBase fall into the following categories and each have a metadata table in the database to represent them:

- File: catch all for data files of any type that are to be made available for download from the FaceBase site. **Important note**: please upload individual files for most of your data types such as .cel, .fastq.gz, .bam, etc. The intention of the Hub is for individual file level information to be annotated rather than bundled as .zip files. Accepted formats: any
- Thumbnail: relatively small, lower fidelity, images (not to be confused with "imaging" data like NiFTI "volumes"). These should be relatively small in file size as they will be loaded on the Web when viewing dataset pages. Accepted formats: JPEG and PNG
- Track: track files to be displayed online in the JBrowse viewer and available via FaceBase's "track hub" for display in the UCSC Genome Browser. Accepted formats: BigBed (bb), BigWig (bw), BED (bed).
- Mesh: 3D mesh files for the online 3D model viewer. Accepted formats: OBJ (must be gzipped and given the file extension 'obj.gz')

The policy of the NIDCR is that primary and derived research data that are made available on the site may be downloaded only by registered users of the FaceBase site. Most users that have a legitimate research interest in obtaining our data will be granted access (i.e., if you are faculty, student, or staff in a university anywhere in the world you are likely to be granted access; if you are in a commercial company or non-profit research institute you will need to state your research interest we will review your request).

Thumbnails, Tracks, and Meshes are publicly available without login to the site.

### Prerequisite for submitting data

1. You should have a FaceBase user account.
2. You should be a member of a FaceBase Spoke project listed in the [project directory](https://www.facebase.org/data/recordset/#1/isa:project).
3. Your user account should be a [member of the user group](#group-membership) associated with your FaceBase spoke project.

## Group Membership

Your FaceBase user account must be associated with the "user group" for your FaceBase Spoke project. The membership link for each project is listed on the project page.

1. Go to the online [project directory](https://www.facebase.org/data/recordset/#1/isa:project).
2. Find your project in the listing (you can search on PI(s) last name, funding, or project description).
3. Click on the "eye" icon to see the detail page of your spoke project.
4. Login to FaceBase using your FaceBase account, if you are not already logged in.
5. Follow the membership link, as circled in this screen shot.
    [[images/project-membership.jpeg]]
6. The link will take you to the group page on the Globus.org site.
7. Click on "Join Group", as circled in this screen shot.
    [[images/join-group.jpeg]]
8. Your membership request will be reviewed and approved by the Hub and/or Spoke PI.

## Get Started

To submit new data, follow these instructions.
1. [Create a Dataset](./Create-a-Dataset)
2. [Upload Files](./Upload-Files)
3. [Describe Samples and Assays](./Describe-Samples-and-Assays)

At present, vocabulary terms are managed by the Hub. If you cannot find a term
you need in order to describe your data, please contact [FaceBase Help](mailto:help@facebase.org).

If you have imaging data, and you have uploaded mesh files, you can
[define surface models](./Define-Surface-Model) for your datasets.
