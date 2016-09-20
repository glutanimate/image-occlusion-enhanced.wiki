<!-- MarkdownTOC -->

- [Basic settings](#basic-settings)
- [Note type and card template](#note-type-and-card-template)
    - [A note of warning](#a-note-of-warning)
        - [Things you should never do](#things-you-should-never-do)
        - [Things you can do](#things-you-can-do)
        - [Fixing a broken note type or template](#fixing-a-broken-note-type-or-template)
    - [Styling tweaks](#styling-tweaks)

<!-- /MarkdownTOC -->

## Basic settings

*Image Occlusion Enhanced* comes with a simple Options menu which you can access from Anki's main screen by going to *Tools* → *Image Occlusion (Options)*. *Question shape color* refers to the color of the shape you will be prompted for on your cards. *Initial shape color* refers to the rest of the shapes.

## Note type and card template

### A note of warning

Editing the IO note type can be dangerous. If you move things around too much the add-on will become confused, resulting in error messages and weird behaviour. So please read the following paragraphs carefully before modifying your note type or template.

#### Things you should never do

Image Occlusion might become unusable if you do any of this:

- delete or rename the *Image Q/A - 2.0 Enhanced* note type
- re-order the fields of the note-type
- add new fields or remove existing ones
- rename the following fields: *Question*, *Answer*, *SVG*, *Original Image*

#### Things you can do

These are all safe to perform, but please make sure you know what you are doing before proceeding:

- rename the following fields: *Header*, *Footer*, *Remarks*, *Sources*, *TempField3*, *TempField4*, *TempField5*
- modify the card template and CSS

#### Fixing a broken note type or template

If you run into any issues after modifying your note type or template you can try restoring them to the defaults by following the instructions on the [Troubleshooting](Troubleshooting#resetting-note-type-and-template-to-the-defaults) page.

### Styling tweaks

These are various styling tweaks for the Image Occlusion card template, some of which were submitted by IO users (thanks!). To apply any of these, simply copy the code on the right and place it at the end of the *Styling* section in the IO *Cards* dialog.

|                 Modification                 |                  CSS code                  |
|----------------------------------------------|--------------------------------------------|
| Always display images in their original size | `img {max-width: none; max-height: none;}` |
|                                              |                                            |