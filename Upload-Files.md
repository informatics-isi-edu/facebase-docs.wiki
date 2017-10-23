Upload files to the FaceBase site. To upload files to FaceBase, you will first
organize a directory of files, and then use the DERIVA-Upload application to
perform the file upload

**IMPORTANT: DO NOT UPLOAD _HUMAN SUBJECTS_ DATA**

Human subjects data are uploaded to FaceBase using a different procedure. Please
contact [FaceBase Help](mailto:help@facebase.org) for more information.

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
previously and associated with your project.

## Upload your files with an interactive application

### Install DERIVA-Upload

1. Go to the [Deriva-Upload releases site](https://github.com/informatics-isi-edu/deriva-qt/releases).
    - Development snapshots area available [here](http://buildbot.isrd.isi.edu/~buildbot/deriva-qt/)
2. Download the latest `DERIVA-Upload-x.y.z.zip` file for your platform (Windows or macOS).
3. Unzip the zip file.
4. Copy the application to your file system:
    - On Windows, drag the `.exe` file to some location (e.g., your desktop or documents folder)
    - On Mac, drag the app file to some location (e.g., applications folder under your home directory)

Mac users: macOS generally prevents applications from opening that were not
installed from the Apple App Store or from "signed developers." To open the upload
application, find it in the Mac Finder, _right-click_ on it, and open. If prompted,
confirm that you want to open the application.

### Using DERIVA-Upload

1. Open the DERIVA-Upload application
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

## Upload your files with a command-line client

In some cases you may want to upload data from a headless server. For this
situation, you may use the `deriva-upload-cli` which is a command-line client (CLI)
that performs the same operations as the `DERIVA-Upload` application. The CLI,
however, requires that you establish a bearer token using an authentication agent
`DERIVA-Auth`. You may run `DERIVA-Auth` on your local desktop or laptop, establish
the token, and run the `deriva-upload-cli` on your remote headless server. A caveat
is that the bearer token will expire in 30 minutes if you shutdown the authentication
agent. For long transfers, keep the authentication agent running on your local
system while the remote transfer is in progress.

### Install DERIVA-Auth

1. Go to the [Deriva-Auth releases site](https://github.com/informatics-isi-edu/deriva-qt/releases).
    - Development snapshots area available [here](http://buildbot.isrd.isi.edu/~buildbot/deriva-qt/)
2. Download the latest `DERIVA-Auth-x.y.z.zip` file for your platform (Windows or macOS).
3. Unzip the zip file.
4. Copy the application to your file system:
    - On Windows, drag the `.exe` file to some location (e.g., your desktop or documents folder)
    - On Mac, drag the app file to some location (e.g., applications folder under your home directory)

Mac users: macOS generally prevents applications from opening that were not installed
from the Apple App Store or from "signed developers." To open the upload application,
find it in the Mac Finder, _right-click_ on it, and open. If prompted, confirm that
you want to open the application.

### Install deriva-upload-cli

You can run these steps however you want, but we recommend running them in a
virtualenv of some form.


1. On your remote server, install deriva-py:
    ```
    pip install --upgrade git+https://github.com/informatics-isi-edu/deriva-py.git
    ```
2. Get familiar with its options:
    ```
    deriva-upload-cli --help
    ```

### Establish an authentication (i.e., bearer) token

1. Open the DERIVA-Auth application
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

From the command-line of your host, you will run a command like this:
```
$ deriva-upload-cli --token <token goes here> www.facebase.org path/to/<dataset accession number>
```

## Review your uploaded files

Return to the FaceBase site to your Dataset record. You should now see your
Files and Thumbnails listed. You will not see the tracks and the 3D meshes just
yet.
