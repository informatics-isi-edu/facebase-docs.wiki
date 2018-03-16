Create a dataset record and add tags.

**Important**: make sure that you are on the [www.facebase.org](www.facebase.org) site. Do not use the _dev_ or _staging_ site for data entry.

## Create the dataset record

Begin your data submission by creating a Dataset record.

1. Go to the [Dataset Create Form](https://www.facebase.org/data/recordedit/#1/isa:dataset)
    - If you are not logged in, you will be redirected through the login flow.
    - You can also get to the Dataset Create Form from 'www.facebase.org' ->
    'Data Browser' -> 'New and Pending Releases' -> '+ Create' button.
    [[images/create-dataset-link.jpeg]]
2. Note that the **Accession** number (this is the unique identifier for FaceBase datasets) will be automatically generated when you submit the form.
3. Pick your Project from the drop down list. This is very important to do correctly. If you assign the new dataset to the wrong project, you will not be able to edit it.
4. Fill in the required fields:
    [[images/create-dataset.jpeg]]
    - Title: enter approximately one sentence of text that summarizes your data submission in a way that is meaningful to the prospective users of the data. Example: "Whole-genome transcriptome profiling of E13.4 Wnt1-Cre;Tgfbr2flfl by microarray of maxilla and mandible".
    - Description: If you are submitting a standalone dataset (i.e., not part of a series), please provide ample description of your dataset. If your dataset is part of a series please reference a description of the series if not repeated for each. Note that the field accepts text with "markdown" rendering. There are controls on the form to help you use the formatting (bold, italics, lists, etc.). The description should provide enough detail so that prospective users of the data could determine whether it may be relevant to their research questions.
5. Click Submit (upper right hand of the form)
6. On the confirmation page, note your Accession number as this will be required for the following steps.

## Add tags

Now that you have added a new Dataset record, you should be back on the display
page for the new Dataset. Since you are logged in as a `FaceBase Writers` you will
see many categories of related records. These related records will start off empty
for your new dataset.

At a minimum, please add tags for the following categories:
- Experiment Type
- Organism

In addition, browse the complete set of categories for which you
may add other tags. These will improve the findability of your data. In general, your
dataset should include as many relevant tags as possible and it is likely that it
should have tags from these categories:
- Age Stage
- Phenotype
- Anatomy

[[images/create-dataset-add-tags.jpeg]]

For each category, add tags using the following procedure:
1. Scroll down the Dataset record page to the category.
2. Click the "Add" link on the right hand side of the category heading.
3. A modal dialog window will open and overlay the page.
4. Scroll through the list and/or search for terms, and note that pagination buttons
   (previous/next) may be found at the bottom of the modal window.
5. Check the checkbox next to each term that applies to your dataset.
6. Click submit.
7. Confirm that your tags appear on the dataset page. If you do not see the tags
   that you just added, refresh your browser page.

Your new dataset record will be in the "pending" status. Learn more about
[dataset status](./Dataset-Status).

## Review

Review your dataset record and then you are ready to continue to [create Experiment, Biosample, and Replicate entries](./Describe-Experiments,-Biosamples,-and-Replicates).
