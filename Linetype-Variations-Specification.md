
So now we have our shape specification, we need to turn this into an SVG path, based on the set of vector directions we have been given and a description of the type of edge (_plain_, _wavy_, _arched_, etc).

## The Edge Variant Specification

(In the discussion below, and the associated code I tend use the terms "edge" and "linetype" interchangeably, they both mean the same thing)

Here are some examples of variant edges:

Linetype Name | Example
------------- | -------
Wavy | ![Wavy](https://drawshield.net/catalog/edges/common//wavy.png)
Angled | ![Angled](https://drawshield.net/catalog/edges/common//angled.png)
Arched | ![Arched](https://drawshield.net/catalog/edges/common//arched.png)
Nowy | ![Nowy](https://drawshield.net/catalog/edges/common//nowy.png)
Escartelly | ![Escartelly](https://drawshield.net/catalog/edges/common//escartelly.png)

The shape specification above gives us an overall shape, but we now need to draw that shape with the variant edge type, with the end result being an SVG path. For this, we provide a linetype specification. Before I explain this, let us first note that there are different categories of linetype:

* lines where there is a repeated pattern - e.g. _wavy_, _indented_ (and most others)
* lines in which there is some sort of central "feature", e.g. _angled_, _nowy_
* lines which have a single "feature" extending the whole length, e.g. _arched_, _double arched_

Secondly, let use also note that any edge can end at one of three points

* Exactly at the end point specified, e.g. _arched_, _escartelly_
* Somewhere "outside" the end point specified, e.g. _angled_, _bevilled_
* Somewhere "inside" the end point specified, e.g. _angled opposite_, _bevilled opposite_

This matters because of the "joins" to the next segment, especially if this join is visible on the shield itself. In particular think about the complications of this at the top and bottom joins on a _chevron_ - we cannot naively just join the end of the previous edge to the specified end point and start again, we need to take account both of where the current line ends and where the next line should start. 

(There are in fact even more complications, but we introduce these when we talk about flags later.)

Each variant edge type is defined by an encoded string, with each part separated by a ':', for example, angled is specified as follows:

`0:100:i:o:h50v-{S}h50:O1`

The meaning of each part is given below.

### Linetype Category (required)

This is a single character with the following meanings:

* 0 - the path section is placed once, at the centre of the edge
* 1 - the path section will occupy the whole of the edge
* \* - the path section should be repeated as many time as will fit on the edge

### Length of path section (required)

This is an integer value giving the end-to-end length of the path section

### Line start position (required)

This is a single character with the following meanings:

* \- - the line starts at the normal position
* i - the line starts inside the normal position
* o - the line starts outside the normal position

### Line end position (required)

This is a single character with the same meanings as above

### Path section (required)

This is an arbitrary length section of an SVG path, it should be a valid fragment of an SVG path element "d" attribute and *must* use relative motions. Movement should be horizontally, from left to right, i.e. in the *A* vector direction. Most paths involve extensive use of the substution values described below.

### Flags (optional)

This is a two character section with the following meanings (the '1' is redundant, I'll remove it soon):

* U1 - This linetype should only appear on the "upper" edges of the shape (even if the shape spec suggests otherwise). This is mostly for _embattled_ and friends which should only appear on the lower side of things if given explicitly.

* R1 / O1 - How the linetype should appear on the "opposite" edge, see discussion below. 

## Substitution values

The whole of the linetype specification can make use of substitution values, these are denoted by braces, with the value to be substituted, optionally followed by an arithmetical operation. There are two possible substitution values:

* S - The requested "size" of the edge features, basically the vertical height of the feature above and below the plain edge. This has a default value of 60 but can be overridden to fit on smaller objects like _barrulets_ or _cottices_.

* D - The total length of the edge (e.g. for the vector A1200, D has the value 1200)

The arithmetic operation can either '*' (multiply) or '/' (divide) and must be immediately followed by an integer or floating point value. So for example, the fragment of path:

`v{S/2}`

Would, with the default size value of 60 be replaced in the output by the string:

`v30`

Note that if you want a *negative* value of a substituted variable is easier to do `-{S}` than `{S*-1}` but both work.

## Example Decoded

With this, we can now make sense of the example given above for the "Angled" edge:

`0:100:i:o:h50v-{S}h50:O1`

This edge is drawn once in the center (0:), it is 100 units long (100:), it starts inside the shape 'i:', ends outside the shape 'o' and consists of 3 path movements, right 50 units, up by the size value, right a further 50 units (hence the overall length of 100 units). Finally there is a flag which shows what should happen on the opposite edge.

## The "Opposite" Edge

One of the additional complexities is how each edge shape should be treated on the "opposite" side. The 'O' and 'R' flags control this

Angled | Nowy
------ | ----
Angled | ![Angled](https://drawshield.net/catalog/edges/common//angled.png) | ![Nowy](https://drawshield.net/catalog/edges/common//nowy.png)

Dancetty | Engrailed
-------  | -------
![Dancetty](https://drawshield.net/catalog/edges/common//dancetty.png) | ![Engrailed](https://drawshield.net/catalog/edges/common//engrailed.png)

## Related Function Calls

The Shape Specification is actually quite a useful format, and over time I have written a few helpful functions that use it.

`function makePath2 ( $shapeSpec, $lineType, $size = 60 )` takes a shape specification as a string, the name of the linetype and optional size and returns a guaranteed valid value that can be placed directly in the "d" attribute of an SVG path element. This is main use of Shape Specifications, returning any of the 70+ major oridinaries and divisions with any of 30+ edge variations, and takes into account flag heights. The horrible, horrible code that does is all contained in `linetypes.inc`.

`function makeVoid ( $spec, $lineType = 'none', $featureSize = 50, $offsetSize = 30 )` like makePath2, returns a "d" value but with the inside "cut away" to create a _voided_ version of the shape. offsetSize is basically how "thick" the remaining part of the original shape is.

`function createCotise($spec, $num, $lineType)` Given a shape spec create either a first, second or third _cottice_, i.e. an "outer" shape like a voided, enlarged version of the shape specification, drawn with any variant edge type (which can different to that of the main shape, and to any other cottice). In the interest of confusion, this function actually returns a complete path element.

These last two functions live in `ordinaries.inc` as they are mainly used on ordinaries.


## Excuses and Apologies

There are probably better ways of doing all of this. It is something that started out fairly simply 10 years ago and has had extra complexity bolted on to it as I found out more about heraldry and the quirks and tricks needed to replicate heraldic practice. Sorry about that.

