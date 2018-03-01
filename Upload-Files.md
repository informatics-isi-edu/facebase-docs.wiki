Upload files to the FaceBase site. To upload files to FaceBase, you will first
organize a directory of files, and then use the DERIVA-Upload application or
the deriva-upload-cli utility to perform the file upload.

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
files for upload. It will process them according to simple rules based on the
subdirectory it finds them in. Please organize your files as follows:

```
<dataset accession number>/
    data/
        any files...
    thumbnails/
        jpeg, jpg, or png files...
    tracks/
        bw, bb, or bed files...
    meshes/
        obj.gz files...
```

The `dataset accession number` must be a valid Dataset Accession Number, created
previously and associated with your project. If you are unsure, refer back to the
[Create a Dataset](./Create-a-Dataset#create-the-dataset-record) instructions.

**Important**: If you are uploading mesh files please [read this](./Define-Surface-Model#known-limitations)
before continuing.

Here is an example of the directory layout.

[[images/upload-files-organize.jpeg]]

## Install DERIVA client tools

We support both an interactive client (GUI) and a command-line client (CLI). There are
binary packages for Windows and macOS and procedures for installing from source for other
platforms.

### Installing from binaries

1. Go to the [Deriva Authentication Agent and Upload Utility (0.4.0)](https://github.com/informatics-isi-edu/deriva-qt/releases/tag/0.4.0) release page.
2. Download the `DERIVA-Upload-0.4.0-{osx|win}.zip` file for your platform (Windows or macOS).
    - If you plan to use the command-line interface for uploading files from a remote host, you
      should instead download the `DERIVA-Auth-0.4.0-{osx|win}.zip` to your desktop or laptop.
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

1. Download the [deriva-py 0.4.0.tar.gz](https://github.com/informatics-isi-edu/deriva-py/archive/0.4.0.tar.gz)
archive and uncompress it.
    ```
    $ tar zxf 0.4.0.tar.gz
    ```
2. Activate your [Python virtual environment](https://docs.python.org/3/tutorial/venv.html).
Here we assume you have created a virtual environment named `deriva-env`. You can install
deriva without using a virtual environment but it is our recommendation that you do.
    ```
    $ source deriva-env/bin/activate
    ```
3. Install `deriva-py` using the Python `pip` utility.
    ```
    (deriva-env) $ cd deriva-py-0.4.0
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
`DERIVA-Auth`. You may run `DERIVA-Auth` on your local desktop or laptop, establish
the token, and run the `deriva-upload-cli` on your remote headless server. A caveat
is that the bearer token will expire in 30 minutes if you shutdown the authentication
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

## Review and update status

Return to the FaceBase site to your Dataset record. You should now see your
Files and Thumbnails listed. You will not see the tracks and the meshes just
yet. You will need to login to the site to see your files until the dataset
"status" has been upgraded to "released".

When you have reviewed your files, update the [dataset status](./Dataset-Status)
to "released".
