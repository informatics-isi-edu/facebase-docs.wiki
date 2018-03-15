Welcome to the [FaceBase](www.facebase.org) data curation wiki. This is the home for documentation of the tools and procedures for data submission and curation on FaceBase.

## Issue Tracker

See this [Issue Tracker](https://github.com/informatics-isi-edu/facebase-curation/issues) for reporting and tracking issues that are the responsibility of the FaceBase Hub.

## Contact Us

For issues or questions, please contact [FaceBase Help](mailto:help@facebase.org).

## Data Submission Overview

FaceBase uses a self-serve process for data submission.

### Who can submit data?

Currently, FaceBase accepts data from a limited set of data producers, often referred to as our "Spoke" projects. We do occasionally receive approval from our Program Officers to accept other data, typically from NIDCR funded projects.

### Human subjects data (restricted data)

Please see the [data access policy](https://www.facebase.org/methods/policies/) on the FaceBase site, regarding what data are classified as 'restricted' (human subjects) data. **Do not** upload any 'restricted' data to the FaceBase site. Instead,
if you have restricted data that is of interested to FaceBase, please [contact us](mailto:help@facebase.org) for special instructions for submitting human subjects data.

For sequencing experiments involving human subjects data (even if your IRB classifies it as open data), you must only submit your raw sequencing data (i.e., fastq files) through the human subjects data submission protocol. However, you may submit your track data files that contain _only_ frequencies or genomic positions through the online tools for display in our genome browser.

### Supported experiment types

FaceBase data should be the product of or useful for craniofacial research. [See the FaceBase site for the listing of currently supported experiment types.](https://www.facebase.org/data/recordset/#1/isa:experiment_type@sort(term))

### Data model

If you are submitting data to FaceBase, we recommend that you begin by reviewing our data model. Key concepts and relationships:

- Project: represents a research project (e.g., a Spoke project, R01 investigation, etc.)
- Person: a directory of persons (name, email, etc.)
  - a person is related to the project as an investigator or a member
- Dataset: represents a unit of data collected and submitted to the FaceBase site. Typically, a dataset represents a whole or a logical unit of an investigation (i.e., a study within an overall investigation/project).
- Experiment (a.k.a., assay): represents a an experiment at a fine-grained unit of detail. It is intended to broadly cover multiple "bioinformatics" (i.e., sequencing or array) and imaging (i.e., various forms of microscopy) assay types. An experiment will generally be conduct on multiple biological replicates. An experiment may reference another experiment as its "control."
- Biosample: represents the biosample used in an study. There may be many biosamples in a dataset and biosamples are generally grouped together and associated with an Experiment as a collection of biological replicates. Note that FaceBase does not collect physical tissue samples. The 'biosample' here is only the metadata used to describe the physical samples used in your experiments.
- Replicate: a 'replicate' entity in the database represents the association between an Experiment and a Biosample entities. To keep things simple for data entry and display, the 'replicate' has simple numeric columns to record the "biological replicate number" and "technical replicate number."
- Enhancer (Assay): represents an enhancer reporter assay.
- Clinical (Assay): represents clinical assays.

### Vocabulary

At present, vocabulary terms are managed by the Hub. If you cannot find a term
you need in order to describe your data, please contact [FaceBase Help](mailto:help@facebase.org).

We are currently working on a major overhaul of our vocabulary terms and data structures. We will 
update this documentation when the revised vocabulary is released on the site.

### Data types

Most data files in FaceBase should be associated with a Replicate entity. If you are submitting sequencing, array, or imaging data, it must be recorded in the following classes of entities and associated with a replicate entity.
- Sequencing Data: "raw" sequencing data (fastq files). These must be gzipped and use the '.fastq.gz' file extension. If you use the common naming scheme to indicate the sequence read number, 'example_1.fastq.gz' or 'example_R2.fastq.gz', the system will automatically extract the read number from the file name.
- Processed Data: data that are derived from sequencing data through a particular pipeline. Usually fastqc reports (.fastqc.tgz or .fastqc.zip), count files (.count), measures in tab-separated format (.tsv), and of course alignment mapping files (.bam) and indexes (.bam.bai).
- Track Data: data that are derived from sequencing or processed data and used in genome browsers, such as BED (.bed), bigBed (.bb), and bigWig (.bw) files.
- Imaging Data: high-resolution 3D or 2D imaging data, such as micro-CT accepted in NIfTI format gzipped (.nii.gz), confocal or other microscopy sources in TIFF or OME-TIFF (.tiff or .ome.tiff), and other sources in JPEG (.jpg or .jpeg).
- Mesh Data: 3D model "mesh" files that are generally derived from imaging data. Currently, we only accept Wavefront OBJ format and it must be gzipped (.obj.gz). If you want these files to be visible online in the Hub's online mesh viewer, we strongly advise that you limit the size of any model (which may include more than one obj.gz mesh object) to under 10 MB. The entire model must be downloaded to the user's browser in order to view, and therefore larger models can be prohibitively time consuming to download for users on slower networks. Multiple mesh data entities can be associated with each imaging data entity.
- Thumbnails: smaller images that give a representation of imaging data. These thumbnails are displayed online in the Hub's data browser and do not require login for users to view and therefore a good way of showing users enough about the images to encourage them to login (or signup) and download your data.  Multiple thumbnails can be associated with each imaging data entity.

Finally, the site allows for an "other" or "generic" files category for the dataset. However, this is only to be used for data files that fall outside of the above categories. Please do not submit any of the above data types in this general "file" category. For example, a good use for the generic file category is a spreadsheet that gives additional measures about your imaging or sequencing experiment that are relevant across your entire dataset and are not specific to any one experiment or replicate or file.

Thumbnails can also be uploaded and displayed directly on the main page of your dataset. In order for a thumbnail to appear on the main page of your dataset, you need to reference your dataset from the thumbnail record's "dataset" field *and* you need to set the "Show On Dataset" field to "True."

### Data sharing policy

The policy of the NIDCR is that primary and some processed research data that are made available on the site may be downloaded only by registered users of the FaceBase site. Most users that have a legitimate research interest in obtaining our data will be granted access (i.e., if you are faculty, student, or staff in a university anywhere in the world you are likely to be granted access; if you are in a commercial company or non-profit research institute you will need to state your research interest we will review your request).
Thumbnails, Tracks, and Meshes are publicly available without login to the site.

### Prerequisite for submitting data

1. You should have a FaceBase user account.
2. You should be a member of a FaceBase Spoke project listed in the [project directory](https://www.facebase.org/data/recordset/#1/isa:project).
3. Your user account should be a [member of the user group](#group-membership) associated with your FaceBase spoke project.

## Group Membership

Your FaceBase user account must be associated with the "user group" for your FaceBase Spoke project. The membership link for each project is listed below:

*  [Brinkley U01DE024417 ](https://www.globus.org/app/groups/db4a2364-e1be-11e7-971e-0ed2d3184bea) 

*  [Chai U01DE24421 ](https://www.globus.org/app/groups/623d80ba-e1be-11e7-8872-0af7ae577cc6)

*  [Fisher/Harris U01DE024434 ](https://www.globus.org/app/groups/02ce30f0-e1c0-11e7-8e18-0ea08e639e9e)

*  [Hallgrimsson/Klein/Spritz U01DE020054 ](https://www.globus.org/app/groups/7bf7a0fe-e1bd-11e7-97a0-0ea08e639e9e)

*  [Hallgrimsson/Marcucio R01 2R01DE019638 ](https://www.globus.org/app/groups/4fd85e80-021c-11e8-ac83-0ea08e639e9e)

*  [Holmes/Van Bakel/Jabs U01DE024448 ](https://www.globus.org/app/groups/a43f7996-e1be-11e7-97a1-0ed2d3184bea)

*  [Hooper/Jones/Williams U01DE024429 ](https://www.globus.org/app/groups/932ccb80-e1bf-11e7-adb4-0ea08e639e9e)

*  [Kesselman U01DE024449 ](https://www.globus.org/app/groups/06bbd43e-e1bf-11e7-8e18-0ea08e639e9e)

*  [Maas U01DE024443 ](https://www.globus.org/app/groups/2618889e-e1c0-11e7-971e-0ed2d3184bea)

*  [Marazita U01DE024425 ](https://www.globus.org/app/groups/276260dc-e1be-11e7-86c2-0ad33c6fcb28)

*  [Selleri/Wysocka U01DE024430 ](https://www.globus.org/app/groups/c8410660-e1bf-11e7-8872-0af7ae577cc6)

*  [Visel U01DE024427 ](https://www.globus.org/app/groups/f091f09a-e1bd-11e7-8872-0af7ae577cc6)

1. Click the link for your group. This will take you to the group page on the Globus.org site.
2. Click on "Join Group", as circled in this screen shot.
    [[images/join-group.jpeg]]
3. Your membership request will be reviewed and approved by the Hub and/or Spoke PI.

## Get Started

The process for submitting data will generally include the following steps (in this order):
1. [Create a Dataset entry](./Create-a-Dataset)
2. [Create Experiment, Biosample, and Replicate entries](./Describe-Experiments,-Biosamples,-and-Replicates)
3. [Upload data files](./Upload-Files)
4. Review your completed datasets with your PI or Co-PIs
5. Notify the Hub at help@facebase.org to _release_ your datasets to the public.

**IMPORTANT** Your datasets _are not released_ until the Hub reviews them and updates their release status.
Until the Hub has released your datasets, they are not visible and usable by the public.
