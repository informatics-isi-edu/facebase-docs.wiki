You must first create a dataset and describe the experiments, biosamples, and
replicates used for that dataset. Once you have completed those steps you may
upload data files.

The steps will generally follow:
1. organize your files into a specific directory hierarchy
2. use one of our desktop or command-line upload tools.

## Human subjects data

**IMPORTANT: DO NOT UPLOAD _HUMAN SUBJECTS_ DATA**

Human subjects data are uploaded to FaceBase using a different procedure. Please
contact [FaceBase Help](mailto:help@facebase.org) for more information.

## Before you begin

Please contact [FaceBase Help](mailto:help@facebase.org) to let us know
approximately how much data (GBs) you will be uploading to the site. In general,
we try to ensure that we have enough storage allocated for new datasets, but
dataset submissions tend to come in "bursts" so informing us is the best way to
help us keep sufficient storage available for new data.

## Organizing your files

The upload application will scan a directory of your choice and identify the
files for upload. It will process them according to rules based on the
subdirectories it finds them in. Please organize your files as follows:

```
<dataset>/<experiment>/<biosample>/<#>/
    seq/
        raw sequencing files (.fastq.gz)
    proc/<mapping-assembly>/
        processed data (.bam, .bam.bai, .count, .tsv, .fastqc{.tgz|.zip})
        track data (.bed, .bb, .bw)
    img/
        high-resolution imaging data (.nii.gz, .ome.tif[f], .aim, .tif[f], .jp[e]g)
    mesh/<derived-from>/
        3D model mesh objects (.obj.gz)
    thumb/<derived-from>/
        low-resolution "thumbnail" images (.jp[e]g, .png)
```

Where:
- `<dataset>` is the Dataset accession number, e.g., `FB00000123`
- `<experiment>` is the _local identifier_ for the experiment, e.g., `RS1234`
- `<biosample>` is the _local identifier_ for the biosample, e.g., `RS1234_1`
- `<#>` is the _technical_ replicate number, e.g., `1`
- `<mapping-assembly>` is the reference genome mapping assembly, i.e., `mm9`, 
    `mm10`, `hg18`, `hg19`
- `<derived-from>` is a directory using the _exact_ same name as a filename 
    _including file extension_ from your raw images under the `img` directory, 
    e.g., `.../my-confocal-image.ome.tiff/...`.

**NOTE** it is generally advised to avoid _special characters_ in your filenames like
`;`, `#`, spaces `' '`, `$`, etc. These have to be converted into what is known as
`%`-encodings per the Web standards. In general, we believe we are able to support
special characters, but this can be a source of confusion and errors at times. For 
more information, see this [Wikipedia article on Percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding).

Here is an example of the directory layout.

[[images/upload-files-organize.jpeg]]

## Install DERIVA client tools

We support both an interactive client (GUI) and a command-line client (CLI). There are
binary packages for Windows and macOS and procedures for installing from source for other
platforms.

### Installing from binaries

1. Go to the [Deriva Authentication Agent and Upload Utility (0.4.4)](https://github.com/informatics-isi-edu/deriva-qt/releases/tag/0.4.4) release page.
2. Download the `DERIVA-Upload-0.4.4-{osx|win}.zip` file for your platform (Windows or macOS).
    - If you plan to use the command-line interface for uploading files from a remote host, you
      should instead download the `DERIVA-Auth-0.4.4-{osx|win}.zip` to your desktop or laptop.
3. Unzip the zip file.
4. Copy the application to your file system:
    - On Windows, drag the ".exe" file to some location (e.g., your desktop or documents folder)
    - On Mac, drag the app file to some location (e.g., applications folder under your home directory)

Mac users: macOS generally prevents applications from opening that were not
downloaded from the Apple App Store or from 'signed developers'. To open the
application, find it in the Mac Finder, _right-click_ on it, and click 'open'. If prompted,
confirm that you want to open the application.

### Installing from source

To use the command-line interface on an alternative platform, you may install from source. *Note*
that only the `deriva-upload-cli` is supported. You will still need to run the DERIVA-Auth agent
on a Windows or Mac OS desktop to establish the authenticated session with the server.

Requirements to install from source:
- [Python 3.5+](https://www.python.org/downloads/),
- `pip` (installed with Python 3.4 and above, by default),
- (Linux users only) `python3-devel` package should be installed for your Linux distro,
- a [Python virtual environment](https://docs.python.org/3/tutorial/venv.html) (recommended).

1. Download the [deriva-py 0.4.4.tar.gz](https://github.com/informatics-isi-edu/deriva-py/archive/0.4.4.tar.gz)
archive and uncompress it.
    ```
    $ tar zxf 0.4.4.tar.gz
    ```
2. Activate your [Python virtual environment](https://docs.python.org/3/tutorial/venv.html).
Here we assume you have created a virtual environment named `deriva-env`. You can install
deriva without using a virtual environment but it is our recommendation that you do.
    ```
    $ source deriva-env/bin/activate
    ```
3. Install `deriva-py` using the Python `pip` utility.
    ```
    (deriva-env) $ cd deriva-py-0.4.4
    (deriva-env) $ pip install .
    ```

## Upload your files with a desktop application

[[images/upload-files-interactive.jpeg]]

1. Open the DERIVA-Upload application
    If you installed from source, you can run `deriva-upload` from the command-line.
2. First time use: you will be asked to "Add server configuration now?"
    - Click Yes
    - On the dialog box click Add
        - Enter host: `www.facebase.org`
        - Enter description: `FaceBase`
        - Enter Catalog ID: `1`
        - Click OK
    - Click OK again
3. Click Login (upper right hand side)
    - This uses your usual FaceBase username and password
4. Click Browse (upper right hand side)
    - Find the directory
    - Select it
    - Click Open
5. Confirm that your files are all accounted for in the "Pending" state.
6. Click Upload (upper left hand side)
7. Confirm that the status of all of your files are now in the "Completed" state.

If there are any errors, they should be reported in the status panel beneath the
file listing panel.

## Upload your files with a command-line inteface

In some cases you may want to upload data from a headless server. For this
situation, you may use the `deriva-upload-cli` which is a command-line client (CLI)
that performs the same operations as the `DERIVA-Upload` application. The CLI,
however, requires that you establish a bearer token using an authentication agent
`DERIVA-Auth`. 

**IMPORTANT** You must run `DERIVA-Auth` on your local desktop or laptop, establish
the token, and run the `deriva-upload-cli` on your remote headless server. A caveat
is that the bearer token will **expire in 30 minutes** if you shutdown the authentication
agent. For long transfers, keep the authentication agent running on your local
system while the remote transfer is in progress.

### Establish an authentication (i.e., bearer) token

[[images/upload-files-authtok.jpeg]]

1. Open the DERIVA-Auth application
    - If you installed from source, you can run `deriva-auth` from the command-line.
2. First time use:
    - In the "Server:" input box enter `www.facebase.org`
    - Click Add
3. Subsequent use:
    - Ensure that the "Server:" field indicates `www.facebase.org`
    - Click Login
3. Follow the prompts in the main panel to login
4. Copy the "bearer" token:
    - Click "Show Token"
    - Click "Show Details..."
    - Copy the token
    - Click "Close"

If there are any errors, they should be reported in the status panel beneath the
file listing panel.

**Important**: You will need to leave this application open until you are finished
transferring files.

When you are finished transferring your files, click "Logout" and exit the
application.

### Using deriva-upload-cli

Get familiar with the CLI options:
```
(deriva-env) $ deriva-upload-cli --help
```

From the command-line of your host, you will run a command like this:
```
(deriva-env) $ deriva-upload-cli --token <token goes here> www.facebase.org path/to/<dataset accession number>
```

## Review the uploaded files

Return to the FaceBase site to your Dataset record. Drill down through the Experiments
and Replicates in order to see the data files that you have uploaded. Make sure that 
their metadata are correct. For example, if you uploaded raw sequencing files, make sure
that the "paired" and "read" attributes are correct in the metadata seen on the site. 
If they are incorrect, click the 'edit' icon, correct the attribute, and 'Submit' the 
updated record.

### Display of thumbnails

If you uploaded thumbnails, and you want those thumbnails to appear on the main page
of your dataset, find the thumbnail record, edit it, and set the "Show In Dataset" 
attribute to "True".

### Display of surface models

If you uploaded 3D model mesh objects (.obj.gz) and you want to display a 3D model on 
the dataset page, follow the instructions to [define surface models](./Define-Surface-Model). 

### Display of Genome Browser tracks

If you uploaded genome browser track data and you want to display your tracks on the
dataset page, go to your dataset, edit it, set the "Genome Browser" field to "true," and
submit the form.
