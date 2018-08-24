# Introduction

This page explains how Drawshield uses SVG files as charges, and how the SVG files must be formatted and constructed. Although the files are standard SVG, and can be viewed and created in programs such as Inkscape, Drawshield requires some specific ways of representing images, and supports only a subset of SVG features. Please ensure that you follow these requirements _very carefully_ or things may not display how you expect!

***

## Instant Start - For those in a Screaming Hurry

Download the file [`svg/charges/geometric/annulet.svg`](https://github.com/karlwilcox/Drawshield-Code/blob/master/svg/charges/geometric/annulet.svg), modify it using only paths, colour it pure yellow, give it a new a new name and upload it to the GitHub repository folder `svg/charges/submissions/&lt;new-name>.svg`

***

## Quickstart - Simple charges for the Impatient Artist

Create a properly valid SVG file with height and width given in **Pixels** (as integers, i.e. no decimal points). Height and width can be anything as it will be scaled as necessary, I normally use around 500 x 500 pixels, but it does _not_ have to be square.

Within the SVG draw your charge _using only basic &lt;path> elements_. Duplicate elements if needed, do not use the <use> element.

Do not use gradients or any fills other than flat colours (although you may use any opacity value). Do not use dashed strokes.

You may use black, white or grey areas for highlighting, shadows etc.

The area(s) that should take the given tincture for the charge should be given a "fill" attribute any of the following hex colours:

#ffff00  (Pure yellow)
#ff0000  (Pure red)
#00ff00  (Pure green)
#0000ff  (Pure blue)

If you want to be given credit on the "create" page, use the RDF framework "creator" element (e.g. the "Creator" field in the "Metadata" tab of the "Document Properties" window in Inkscape).

Post your file to the Github repository "svg/charges/submissions/&lt;charge-name>.svg" and I will test it, add any new words required to the lexicon and move the file somewhere more appropriate!

***

Complete details, in order of increasing flexibility and complexity follow.

## Charge SVG File Organisation

Within the DrawShield source code, charges are found in the folder svg/charges/&lt;group>, where &lt;group> is an arbitrary "category" that can be any string. The groups exist for several reasons:

1. To help organise and charges when I need to edit them(!)
1. To allow for the same name in different groups (No current examples, but there if needed)
1. To allow certain advanced features to applied to an entire group (for example, proper colours, flexibility and so on)

In general, you need not worry too much about the group as long it has a sensible name and is correctly matched up to the keyword discussed in the next section.

## SVG File Name and Relationship to the Blazon

The DrawShield parser takes a blazon and splits it up into the component parts to be drawn. Each component part is given a "keyword". In the case of charges the keyword consists of two parts, the group name (from above) and the name of the charge. The file parser/english/charge.inc lists all the charges currently recognised by drawshield. Let use consider the entry for the annulet:

`      array ( 'annulets?', 'geometric/annulet' ),`

What this tells the program is that whenever it is looking for a charge and finds the word "annulet" or "annulets" then it should draw the contents of the SVG file found at the location `svg/charges/geometric/annulet.svg`. When submitting your new charge it would be helpful to include with it (as an e-mail, an XML comment within the file, or somewhere in the metadata) the following information:

* A suggested group name for your charge (see the folder `svg/charges/` for the existing groups)
* The word(s) to be searched for in the blazon - be sure to include:
 * Plural forms
 * Alternative spellings
 * Alternative names (also with plural forms and alternative spellings)

This will ensure that the parser will correctly recognise and draw your charge in all its forms.

(For charges that can be drawn in different ways see also the section below on "Charge Postures")

## Contents of the SVG File

### File Format

The file should be valid SVG (XML). The top level element, &lt;svg> **must** include attributes for "width" and "height", which must be specified as integer pixel values. The "viewbox" attribute should not be used, or if it is present, should just match the given width and height. Your charge should occupy the limits of the width and height (i.e. each edge should touch the charge somewhere).

In **Inkscape** the necessary header can be ensured by going to the "Document Properties" window and using the following settings:

* Display Units: px
* Custom size -> Units: px
* Scale -> Scale x: 1.00000

And then with nothing selected in the drawing window open the dropdown "Resize page to content" and click the button "Resize page to drawing or selection".

Finally, when submitting the finished file it is preferred to use "File -> Save As" and chose the format "Plain (SVG)" from the dropdown at bottom right. (This is not vital, but makes your file much smaller).

## Drawing Contents

It is safest if the drawing contains only &lt;path> elements. You can draw using any of the tools provided but ensure that the result is converted to a path afterwards. In **Inkscape** this can be done by selecting objects and using the menu item "Path -> Object to Path". 

Paths may be transformed as required, but if you want to use multiple copies of the same path please ensure that you make full copies and not <use> elements. In **Inkscape** this means always using the menu item "Edit -> Duplicate" **NOT** "Edit -> Clone -> Create Clone". (If you find that you have used clones, or find it easier to work with them then you can convert to full duplicates at the end of your drawing, just select all items and use the menu item "Edit -> Clone -> Unlink Clone").

You may use group elements <g> as much as you like, nested and transformed to any depth. 

Most other things will **NOT** work as you expect, in particular gradient fills will be ignored, as will embedded bitmaps, masks and clipping paths. For maximum chance of success, remember KISS, "Keep It Simple Stupid"!

## Colours, Fills and Strokes

Those parts of the drawing that should take the given tincture (e.g. be coloured blue in "an annulet azure") should be given a fill attribute with a pure colour; any of the following:

#ffff00  (Pure yellow)
#ff0000  (Pure red)
#00ff00  (Pure green)
#0000ff  (Pure blue)

In **Inkscape** these can all be found in the default colour bar at the bottom of the screen just to the right of the grays - with the object selected a left click on the appropriate colour will create the necessary fill attribute.

When using the charge in the final shield, DrawShield will replace all of the fill attributes above with the appropriate tincture colour.

You should use strokes to outline your charge - not every path needs to have a visible stroke but I believe that charges stand out more clearly from the field of the shield if they are given a visible stroke, so please set your path stroke widths to an appropriate size and make them either black or grey.

When using the charge in the final shield, DrawShield will replace all of the visible stroke colour attributes with a light grey. (This also ensures that you charges are visible if the user wants to print an uncoloured version for colouring in).

## Highlights and Shading

You can fill paths with pure black, pure white or any shade of gray if you want to highlight or darken a particular area. For example, creatures may their eyes drawn as a pure white background with a pure black pupil, these will be maintained "as is" in the final drawn image.

If you want to provide simple shading (but **not** gradients) then you can create a path and fill it with any shade of gray with an opacity of less than 1. (I recommend that paths used for shading do not have visible strokes). Ensure that these shading paths are on top of the base colour and they will be left "as is" in the final drawn image, with the selected tincture visible through the shading as a slightly darker colour. For an example of this look at the charge `svg/charges/geometric/billet.svg`.

