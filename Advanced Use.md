Important note: *Image Occlusion Enhanced has recently undergone a major update which means that most of the information provided in this Wiki only applies to the latest version. Please make sure to update your local add-on installation and read [this section](Upgrading) before proceeding.*

<!-- MarkdownTOC -->

- [General Workflow](#general-workflow)
    - [Hotkeys](#hotkeys)
- [The Masks Editor](#the-masks-editor)
    - [Video Tutorial](#video-tutorial)
    - [Hotkeys](#hotkeys-1)
    - [Grouping Items](#grouping-items)
    - [Custom Labels](#custom-labels)
    - [Shape Variety](#shape-variety)
- [The Fields Tab](#the-fields-tab)
    - [Using All Available Fields to Their Full Extent](#using-all-available-fields-to-their-full-extent)
    - [Syncing Fields between IO and Anki](#syncing-fields-between-io-and-anki)
    - [Adding Information about a Specific Label](#adding-information-about-a-specific-label)

<!-- /MarkdownTOC -->

## General Workflow

### Hotkeys

**All Modes**

- <kbd>Alt</kbd> + <kbd>M</kbd>: Switch focus to Masks Editor
- <kbd>Alt</kbd> + <kbd>F</kbd>: Switch focus to Fields Tab
- <kbd>Ctrl</kbd> + <kbd>Tab</kbd>: Switch Tabs
- <kbd>Ctrl</kbd> + <kbd>1..9</kbd>: Focus field 1..9 respectively
- <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd>: Focus Tags
- <kbd>Ctrl</kbd> + <kbd>R</kbd>: Reset all fields aside from sticky fields
- <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>: Reset all fields
- <kbd>Alt</kbd> + <kbd>I</kbd>: Change image
- <kbd>Alt</kbd> + <kbd>C</kbd>: Close dialog

**Adding Mode**

- <kbd>Alt</kbd> + <kbd>A</kbd> or <kbd>Ctrl</kbd> + <kbd>Return</kbd>: Create "Hide All, Reveal One" notes
- <kbd>Alt</kbd> + <kbd>R</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Return</kbd>+ : Create "Hide All, Reveal One" notes
- <kbd>Alt</kbd> + <kbd>O</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Return</kbd>: Create "Hide One, Reveal All" notes

**Editing Mode**

- <kbd>Alt</kbd> + <kbd>E</kbd> or <kbd>Ctrl</kbd> + <kbd>Return</kbd>: Edit Cards
- <kbd>Alt</kbd> + <kbd>A</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Return</kbd>: Add New Cards

## The Masks Editor

### Video Tutorial

Please refer to the following tutorial video for a general overview of the topics covered in this Wiki section:

[![YouTube: Image Occlusion Enhanced for Anki - The Editor](https://i.ytimg.com/vi/9WTVnc9ptQw/mqdefault.jpg)](https://www.youtube.com/watch?v=9WTVnc9ptQw)

Please understand that some of the points in the video might be out of date. You will always find the most recent information in this Wiki.

### Hotkeys

- hold down <kbd>Shift</kbd> while clicking to select multiple shapes
- <kbd>G</kbd> to group items
- <kbd>A</kbd> to select all items in the current layer
- <kbd>S</kbd> for the selection tool
- <kbd>R</kbd> for the rectangle tool
- <kbd>E</kbd> for the ellipse tool
- <kbd>V</kbd> for the line tool
- <kbd>T</kbd> for the text tool
- <kbd>F</kbd> or <kbd>Ctrl + F</kbd> to fit the image to the canvas
- <kbd>CTRL+Z/Y</kbd> to undo/redo
- <kbd>X</kbd> to show the layers side panel

### Grouping Items



### Custom Labels

You can use the *Layers* dialog to create custom labels:

- click on the right-sided labels side pane in the Masks Editor; a panel with all active layers will appear
- select the *Labels* layer by left-clicking on it in the labels list
- anything you draw while this layer is active will appear above your picture, but below the occluding shapes
- when you want to draw the occlusion masks again, simply re-select the *Shapes* layer

### Shape Variety

It doesn't always have to be rectangles and lines. There are quite a few more advanced shapes available in the mask editor's arsenal:

- *Arrows*: Draw a line using the line tool and select it. A drop-down box labeled *arrows* should appear in the top bar. Choose the arrow head you want or use the *markers* tool beside it for a larger variety of decorations
- *Shape Library*: Click on the cylinder-like tool in the tools pane. A drawer with a variety of predefined shapes will appear. You can use any of these to draw your masks or labels.

## The Fields Tab

### Using All Available Fields to Their Full Extent

*Image Occlusion Enhanced* comes with four new fields, *Remarks*, *Sources*, *Extra 1* and *Extra 2*. In total, you now have six different fields to choose from when adding additional information to your IO notes.

So what should you use these fields for? Well, you can [customize and rename](Customization#Options) them however you please, but here are some suggestions:

- *Header* field: appears both on the front and back of your cards. I would use this for short titles that put your image in the right context. Notes in the browser can be sorted by this field, so make sure to choose a descriptive title.
- *Footer*: appears both on the front and back of your cards. You could use this for hints, mnemonics, recall prompts, etc.
- *Remarks* fields: Only appears on the back. Best suited for additional information, trivia, etc. Use this to nourish a big-picture understanding of the subject.
- *Sources*: Only appears on the back. The best place to put references, links to your sources, lecturers etc. Very important if you ever want to go back and read up on the topic at hand.
- *Extra 1* / *Extra 2*: Not assigned to the card template by default. These differ from the other field in that, by default, they are [skipped when editing a note](#adding-information-about-a-specific-label). They are a great way of adding information about a specific label to your notes.

### Syncing Fields between IO and Anki

The add-on provides a way to sync a defined list of fields between Anki's regular Editor window and the IO Editor. This can be useful when regularly switching between note types that use identical fields. For instance, if you have a basic note type with a `Sources` field you might want the IO Editor to use the last value of that field in Anki and vice-versa.

This option is inactive by default, but you can enable it for a specific field by setting the *Remember last input* option for that field from Anki's "Fields" dialog. Alternatively you can use the [Frozen Fields](https://ankiweb.net/shared/info/516643804) add-on to change this setting on the fly.

### Adding Information about a Specific Label

By default, all fields aside from *Extra 1* and *Extra 2* fields will be available for batch-modifications in Editing mode. This means that changes to these fields will be synced across all sibling IO notes. Any note-specific content will be overwritten.

You can exclude fields from this by setting them to be ignored in Editing mode. For detailed instructions on how to do this, check out the *Miscellaneous Settings* section of the [Options Wiki](Customization#options).