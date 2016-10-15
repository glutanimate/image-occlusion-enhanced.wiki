<!-- MarkdownTOC -->

- [Adding Cards](#adding-cards)
    - [Video Tutorial](#video-tutorial)
    - [General Instructions](#general-instructions)
- [Editing Cards](#editing-cards)
    - [Video Tutorial](#video-tutorial-1)
    - [General Instructions](#general-instructions-1)
    - [Note Editing, the Media Collection, and Syncing](#note-editing-the-media-collection-and-syncing)
    - [Performance Considerations](#performance-considerations)

<!-- /MarkdownTOC -->

## Adding Cards

### Video Tutorial

Please refer to the following tutorial video for a general overview:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)

**Video Errata/Updates for Image Occlusion ≥1.0.0**

*Occlusion modes*

- The *nonoverlapping* occlusion type is now called *Hide All, Reveal One*
- The *overlapping* occlusion type is now called *Hide All, Reveal All*
- A new occlusion type called *Hide All, Reveal All* is now available. Functionally this one sits between the other two in that it hides all masks on the front, but also reveals all of them on the back.

*Changing the image*

You can now switch to a different image right from the IO Editor dialog. So if you're adding a lot of IO notes in series you won't have to switch back between Anki and the IO window. The old method still works of course.

### General Instructions

WIP

## Editing Cards

### Video Tutorial

As this is a new feature in version 1.0.0 of the add-on there is no video covering this topic, yet.

### General Instructions

**Launching IO in Editing Mode**

You can invoke IO's Editing mode by clicking on the IO button in Anki's browser or when editing a note from the Reviewer. Notes will only be editable if they fulfill all of the following criteria:

- Correct note type, i.e. *Image Occlusion Enhanced*
- A valid *ID (Hidden)* field
- A valid *Original Mask* field

Please see [here]() for instructions on how you to convert older IO notes into editable notes.

**Editing Notes**

![Screenshot of IO in Editing Mode]()

*General princple*

When editing a single note, all changes to the fields or masks will be propagated to all notes that were created alongside the current note when the note generation button was clicked ("sibling notes"). For changes specific to a single card, i.e. a single occluded item, you will have to use Anki's regular editing screens.

----------

**Important**: Please don't modify any of the following fields when you are in Anki's Browser or Editing window: 

- ID (hidden)
- Question Mask
- Answer Mask
- Original Mask

Modifications to these fields might break your notes and/or make them uneditable.

----------

**Important**: Actions performed in Image Occlusion's *Editing Mode* cannot be easily undone, so please make sure to check your changes twice before applying them.

The only exception to this are purely textual changes to fields like the header or footer of your notes. These can be fully reverted by using Ctrl+Z in the Browser or Reviewer view.

----------

*Fields and Tags*

This works as you would expect. Any changes to the entry fields will be applied to all sibling notes. If you want to exempt a specific field from being globally editable you can add it to the list of hidden fields in IO's [Options dialog]().

*Masks*

Each mask shape represents a card. Changes to the mask will edit the corresponding card in place, preserving its scheduling information. Removing any of the existing shapes will remove the corresponding card. New shapes will generate new cards.

New groups of existing shapes are treated as new shapes, each generating a new card while deleting all cards of the shapes that are now grouped. The same principle, only in reverse, applies to dissolving an existing group.

*Occlusion Type*

The add-on will use the original occlusion type by default. You can change this by using the dropdown box on the bottom left. 

*Image*

Use the *Change Image* button on the bottom left to change the image. If the new image is bigger or smaller than the old one please make sure that your shapes don't end up outside of the canvas area. Otherwise cards with empty masks will be generated.

*Deck*

The Deck Selector only works for the *Add New Cards* button (see below). Please use Anki's Browser for changing the deck, as you would with any other type of note.

**Creating New Note Batches**

If you click on the *Add New Cards* button while in *Editing Mode* a completely new batch of cards will be generated, leaving your originals untouched.

### Note Editing, the Media Collection, and Syncing

Anki's default way of checking for updated media might lead to some unexpected behaviour when syncing. Here is how each kind of action will affect Anki:

*Textual changes*

Purely textual changes to your notes won't modify any of your media files and will sync without any hitch.

*Modifications to existing masks*

Modifications to your masks that don't create new shapes or delete existing ones will only update existing files in your media collection. Anki doesn't detect changes to these existing files as long as no new files are added or old ones removed. In practice this means that your modifications to existing shapes won't sync until you create new Image Occlusion notes or add other new images/files to Anki. 

I am currently investigating the possibility of forcing a sync whenever IO masks are updated.

*Modifications that create new masks*

These will create new files in your media collection that will be synced as usual. Please note that the add-on does not remove obsolete mask files automatically. You will have to use Anki for this by going to *Tools* → *Check Media* and removing all unused entries there.

*Modifications that delete existing masks*

The same principle regarding unused files also applies here. Changes might only sync after performing a media check or after creating other Image Occlusions as elaborated above.

### Performance Considerations

While the general memory use of *Image Occlusion Enhanced* has been reduced significantly with version 1.0.0, the Editing mode is somewhat exempt from this. The core issue lies in the fact that Anki caches all image files by default. This means that changes to masks would usually not be visible without restarting Anki. The add-on works around this fact by manually forcing Anki to drop its image and web render cache. Unfortunately this seems to lead to about 10-15 MB of additional memory use with each editing session. I don't know if this is the typical behaviour or a bug, but this additional memory stacks up over time.

So depending on your system's capabilities, restarting Anki every now and then might be a good idea if you have to edit a lot of IO notes.