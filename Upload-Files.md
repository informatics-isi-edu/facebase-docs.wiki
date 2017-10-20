Upload files to the FaceBase site. The FaceBase site is based on a data management framework called DERIVA. You normally won't be aware of that, but in this step you will need to get the "DERIVA-Upload" client tool.

<span style="color:red">
**IMPORTANT: DO NOT UPLOAD HUMAN SUBJECTS DATA**
</span>

Human subjects data are uploaded to FaceBase using a more secure method. Please contact [FaceBase Help](mailto:help@facebase.org) for more information.

## Prerequisites

1. Go to the [Deriva-Upload releases site](https://github.com/informatics-isi-edu/deriva-qt/releases).
    - Development snapshots area available [here](http://buildbot.isrd.isi.edu/~buildbot/deriva_qt/)
2. Download the latest `DERIVA-Upload-x.y.z.zip` file for your platform (Windows or macOS).
3. Unzip the zip file.
4. Copy the application to your file system:
    - On Windows, drag the `.exe` file to some location (e.g., your desktop or documents folder)
    - On Mac, drag the app file to some location (e.g., applications folder under your home directory)

Mac users: macOS generally prevents applications from opening that were not installed from the Apple App Store or from "signed developers." To open the upload application, find it in the Mac Finder, _right-click_ on it, and open. If prompted, confirm that you want to open the application.

## Organizing your files

The upload application will scan a directory of your choice and identify the files for upload. It will process them according to simple rules based on the subdirectory it finds them in. Please organize your files as follows:

```
<dataset accession number>/
    data/
        any files...
    thumbnails/
        jpeg, jpg, or png files...
    tracks/
        bw, or bb files...
    meshes/
        obj.gz files...
```

The `dataset accession number` must be a valid Dataset Accession Number, created previously and associated with your project. 

## Upload your files

1. Open the DERIVA-Upload application
2. First time users: you will be asked to "Add server configuration now?"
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

If there are any errors, they should be reported in the status panel beneath the file listing panel.

## Review your uploaded files

Return to the FaceBase site to your Dataset record. You should now see your Files and Thumbnails listed. You will not see the tracks and the 3D meshes just yet.
