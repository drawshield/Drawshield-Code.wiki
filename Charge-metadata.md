# Charge Metadata

In principle, using a charge is fairly simple - calculate the size and position, scale and transform to suit, set an appropriate fill. There are however some complications, most of which are encoded in various ways within the source SVG file of the charge. These are described in detail in the section on [creating charges](Creating-Charges.html).

In addition, there is further information associated with some charges - I may, in future, place this information encoded in some fashion in the metadata of the souce SVG file (like the "creator" information) but the details of implementing this need a bit more thought. (Another option is a file of metadata per charge category, which is probably a good compromise)

Until that is done, this additional information is maintained in two separate code files, covering "proper" colours and "everything else".

## Proper Colours

TO BE DONE

## Everything Else

All the other additional information is maintained in the source file svg/metadata.inc. The information may be associated with either a complete group of charges (e.g. all crowns), or with a specific charge (e.g. cross/long). The group name is not required, (e.g. flail), just be careful if there are multiple groups containing the same charge name - the results may or may not be what you intend.

Groups and charges are contained in separate associative arrays, the key is the group or charge name, and the value is another associative (sub-)array. The possible keys and values of this sub-array are as follows:

### demi

This describes how the charge should be depicted if it is described as "demi". Two values are allowed, 'horizontal' (you will see the top half of the charge), 'vertical' (you will see the dexter side of the charge).

### orient_to_ordinary

This takes the value 1 or -1 and tells the program whether the charge should be placed in the same orientation as bend, fess or pale if it is placed "on" the ordinary. THIS IS NOT FULLY IMPLEMENTED YET.

### horizontal

This plays a similar role to orient_to_ordinary when the charge itself is placed bendwise, fesswise etc. Again, IT IS NOT FULLY IMPLEMENTED and may well be combined with the item above...

### fimbriate

This may take the values true or false and indicates whether the charge can be fimbriated. If not present 'false' is assumed.

### superposition

This describes how charges that are "on" the current charge will be placed. By default, the "on" charge(s) will be placed in the center of the underlying charge and scaled to about 3/4 of the size of the underlying charge. This metadata allows that default to be overridden and can take up to three comma-separated numeric values. The values are:

1. The X coordinate of the centre of the superposed charges, expressed as a percentage of the width of the underlying charge
1. The Y coordinate of the centre of the superposed charges, expressed as a percentage of the height of the underlying charge
1. The scale of the superposed charges, expressed as a percentage of the size of the underlying charge

For the coordinates, 0,0 places the centre of the superposed charges at the top left of the underlying charge, 100,100 at the bottom right.

For the scale 100 will completely obscure the underlying charge, anything less will leave at least the outer parts of the underlying charge visible.

This item of metadata can be used to place superposed charges in a particular size and a particular location on specific underlying charges.

### hflex / vflex

These are multipliers which tell how much the charge is able to stretch to fill the available space. The default value is "1", which means that the charge cannot stretch at all. A value of 1.5 indicates that it can be stretched to 150% of normal size, a value of 2 200% and so on.

### fixStroke

The program tries to choose a stroke colour that is a good contrast to the body colour that is used for the charge - this doesn't always work and if the fixStroke item exists then a fixed colour will be used instead. The value of this colour will be whatever is set to charge-stroke in the current palette (by default, #696969 - see svg/schemes/drawshield.txt)


