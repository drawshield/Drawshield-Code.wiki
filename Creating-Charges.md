# Introduction

This page explains how Drawshield uses SVG files as charges, and how the SVG files must be formatted and constructed. Although the files are standard SVG, and can be viewed and created in programs such as Inkscape, Drawshield requires some specific ways of representing images, and supports only a subset of SVG features. Please ensure that you follow these requirements _very carefully_ or things may not display how you expect!

***

## Instant Start - For those in a Screaming Hurry

Download the file `svg/charges/geometric/annulet.svg`, modify it using only paths, colour it pure yellow, give it a new a new name and upload it to `svg/charges/submissions/<new-name>.svg`

***

## Quickstart - Simple charges for the Impatient Artist

Create a properly valid SVG file with height and width given in **Pixels** (as integers, i.e. no decimal points). Height and width can be anything as it will be scaled as necessary, I normally use around 500 x 500 pixels, but it does _not_ have to be square.

Within the SVG draw your charge _using only basic <path> elements_. Duplicate elements if needed, do not use the <use> element.

Do not use gradients or any fills other than flat colours (although you may use any opacity value). Do not use dashed strokes.

You may use black, white or grey areas for highlighting, shadows etc.

The area(s) that should take the given tincture for the charge should be given a "fill" attribute any of the following hex colours:

#ffff00  (Pure yellow)
#ff0000  (Pure red)
#00ff00  (Pure green)
#0000ff  (Pure blue)

If you want to be given credit on the "create" page, use the RDF framework "creator" element (e.g. the "Creator" field in the "Metadata" tab of the "Document Properties" window in Inkscape).

Post your file to the Github repository "svg/charges/submissions/<charge-name>.svg" and I will test it, add any new words required to the lexicon and move the file somewhere more appropriate!

***

Complete details, in order of increasing flexibility and complexity follow.

## Charge SVG File Organisation

Within the DrawShield source code, charges are found in the folder svg/charges/<group>, where <group> is an arbitrary "category" that can be any string. The groups exist for several reasons:

1. To help organise and charges when I need to edit them(!)
1. To allow for the same name in different groups (No current examples, but there if needed)
1. To allow certain advanced features to applied to an entire group (for example, proper colours, flexibility and so on)

In general, you need not worry too much about the group as long it has a sensible name and is correctly matched up to the keyword discussed in the next section.




