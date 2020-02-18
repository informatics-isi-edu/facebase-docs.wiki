A **dataset** represents a unit of data collected and submitted to the FaceBase site. Typically, a dataset represents a whole or a logical unit of an investigation (i.e., a study within an overall investigation/project). When you submit your data, the first step is creating the **dataset record**, which acts as a container record that describes the unit of data as a whole.

This page describes how to create a dataset record and add tags that will allow your data to be discovered in searches. 

**Important**: make sure that you are on the [www.facebase.org](www.facebase.org) site. Do not use the _dev_ or _staging_ site for data entry.

## 0. Make sure you are in the right authentication (Globus) group

If you haven't already, read and comply with the [prerequisites for submitting data](Data-Submission-Process#prerequisite-for-submitting-data) and make sure you have joined the group set up by the Hub.

## 1. Create the dataset record

Begin your data submission by creating a Dataset record.

1. Go to the [Dataset Create Form](https://www.facebase.org/chaise/recordedit/#1/isa:dataset)
    - If you are not logged in, you will be redirected through the login flow.
    - You can also get to the Dataset Create Form from 'www.facebase.org' ->
    'Data Browser' -> 'Datasets' -> 'All Datasets' -> '+ Create' button.
    [[images/create-dataset-link.png]]
2. Note that the **Record ID** number (this is the unique identifier for FaceBase datasets) will be automatically generated when you submit the form.
3. Fill in the required fields:
    
    [[images/create-dataset-form.png]]
    
    - _Title_: Enter approximately one sentence of text that summarizes your data submission **in a way that is meaningful to the prospective users of the data**. Example: "Whole-genome transcriptome profiling of E13.4 Wnt1-Cre;Tgfbr2flfl by microarray of maxilla and mandible".
    - _Project_: Choose the project the Hub created for you from the dropdown list.
    - _Released?_: Make sure this says "false". 

    Although the following fields are not required, we highly recommend that you use them to help users understand more about your data:
    - _Description_: Enter a description with enough detail so that prospective users of the data can determine whether it may be relevant to their research questions.
        - If you are submitting a standalone dataset (i.e., not part of a series), please provide ample description of your dataset. 
        - If your dataset is part of a series, please reference a description of the series if it is not repeated for each set. 
        - Note that the field accepts text with "Markdown" rendering. There is a toolbar available to help you format the text (with icons for bold, italics, lists, etc.). 
    - _Study Design_: Use this field to add more details about the design of this study.
    - _Show in Genome Browser?_: If your study includes bioinformatic track files, choose "true".
5. When you are finished Click _Submit_ (upper right hand of the form).

## 2. Add tags for filtering and search

Now that you have added a new Dataset record, you should be back on the display
page for the new Dataset. Since you are logged in, you will see many categories of related records which are currently empty.

At a minimum, please add tags for the following categories using the "Add Record" button:
- _Experiment Type_
- _Organism_

[[images/base-record.png]]

We encourage you to use as many tags as apply to make your data more discoverable. Other likely tags are:
- _Age Stage_
- _Phenotype_
- _Anatomy_
- _Gene_ 

[[images/choose-tags.png]]

For each category, add tags using the following procedure:

1. Scroll down to the category.
2. Click the _Add_ link on the right hand side of the category heading.
3. A modal dialog window will open and overlay the page.
4. Scroll through the list and/or search for terms, and note that pagination buttons
   (previous/next) may be found at the bottom of the modal window.
5. Click the checkbox next to each term that applies to your dataset.
6. Click _Submit_ at the upper right corner of the modal window.
7. Confirm that your tags appear on the dataset page. If you do not see the tags
   that you just added, refresh your browser page.

Your new dataset is only visible to you and other members of your project until it is released by the Hub. Learn more about
[dataset status](./Dataset-Status).

## Review

Review your dataset record and then you are ready to continue to the next phase: [creating Experiment, Biosample, and Replicate entries](./Describe-Experiments,-Biosamples,-and-Replicates).
