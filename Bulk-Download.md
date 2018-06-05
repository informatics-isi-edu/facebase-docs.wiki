## Bulk Download of Sequencing Data

You may download all of the raw sequencing data files (.fastq.gz) for RNA-seq
and ChIP-seq datasets.

1. You must have a FaceBase User account
    - Go to [FaceBase](www.facebase.org) and sign up
2. Install the client tools. See [Deriva Clients](./Deriva-Clients).
    - Install DERIVA-Auth on your desktop computer
    - Install DERIVA Python (deriva-py) on the computer where you want to download the files to.
3. Establish an authentication token. See [Authentication Tokens](./Deriva-Clients#Authentication-Tokens).
4. Download a copy of the [fb-seq-bag.json download specification](./fb-seq-bag.json)
    - If you want to do a _dry run_ before really downloading an entire dataset,
    open the `fb-seq-bag.json` file and search-replace `"download"` with `"fetch"`
    - When you run the download client in the next step it will create a 'fetch'
    file that lists the files _to be downloaded_ but will not actually download
    them
5. Pass the cookie during your cURL request to access files.
    ```
    $ deriva-download-cli --catalog 1 www.facebase.org fb-seq-bag.json <output-dir> accession=<dataset>
    ```
    - where `<output-dir>` is the directory under which the downloaded files will be stored
    - and where `<dataset>` is the dataset "accession number" (e.g., 'FB00000123')

## Download One Seq Experiment

To download all of the sequencing data for one experiment, instead of the entire dataset, use the following
specification files.

- [RNA-seq experiments](./fb-rna-seq-exp-bag.json)
- [ChIP-seq experiments](./fb-chip-seq-exp-bag.json)

Use the command described above but add `experiment=<experiment_RID>` to the commands. For example:

```
$ deriva-download-cli --catalog 1 www.facebase.org fb-rna-seq-exp-bag.json <output-dir> accession=<dataset> experiment=<experiment_RID>
```

Note that if you attempt to download RNA-seq data from an experiment that has only ChIP-seq data the command will 
terminate in an error.

