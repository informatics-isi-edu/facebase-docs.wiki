These instructions are for adding 3D models to the FaceBase site. We assume
you have uploaded 'meshes' to the site per the [upload instructions](./Upload-Files).
The instructions here assume you are logged in to the FaceBase site.

## Known Limitations

At this time, we know of the following limitations:

- Mesh file names must not include the '`;`' character, and it is probably best to avoid
any "special characters" in mesh file names until further notice.

## Create the model record

[[images/define-surface.jpeg]]

1. Go to your Dataset page.
2. Scroll down the page to the '3D Surface Models' section.
3. Click the 'Add' link to the right of the section heading.
4. Fill in the form:
    - You must enter a 'Label' (i.e., name) for the model.
    - We recommend entering a short description.
    - You _should_ use the 'Derived From' field to link this model to one of your
      imaging assays.
    - You can define a background color (Bg Color R...) in RGB color space using
      values from 0..255.
    - You can always come back and edit these values.
5. Click 'Submit Data'

## Add meshes to your model

1. Go to your 3D Surface Model page. If you just followed the instructions
    above, you will be on the right page.
2. Scroll down to the 'Mesh Model Objects' section.
    [[images/define-surface-add-mesh.jpeg]]
3. Click the 'Add' link to the right of the section heading.
4. Fill in the form:
    - You must pick the 'Mesh'. When you 'Pick a value' you will get a listing
      of the known mesh files in the catalog. You can search for your mesh based
      on its file name or its accession number. It is also possible to directly
      upload a new mesh by clicking the '+' on the upper right hand side of the
      modal dialog.
      [[images/define-surface-pick-mesh.jpeg]]
    - You can customize the color (Color R...) in RGB color space.
    - You can customize the opacity. Note: there are some flaws with opacity
      rendering and you should report problems to us if you encounter them.
5. Click 'Submit Data'

## Review your new surface model

To review your entry, you will need to go back to the Dataset page. You may
need to refresh the page for the changes to take effect.

**Known issue**: At the moment, there is a known limitation of the system that
may prevent your model from showing up immediately. A fix is in the pipeline
and the problem will be resolved in the coming weeks.
