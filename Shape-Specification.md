# Describing Shapes in DrawShield

## Background

DrawShield uses SVG data to render shield images. In the case of charges, the program simply uses an SVG source file and embeds this in the output, changing fills as required. This approach is not ideal for ordinaries and divisions as there are potentially, tens of thousands of variations. Consider that there are around 40 ordinaries, 30 divisions and many of these support 30 variant edges, and can be fimbriated, with 1, 2 or 3 cottices, and those cottices themselves can have variant edge types...

To bring some order to this we combine two elements to create an ordinary or a division:

1) A specification of the overall shape, in terms of its edges

2) A specification of how each variant edge type is drawn along an edge, and how it joins other edges

The combination of these two elements is a SVG path specification that can then be filled and stroked as required.

In addition, functions are provided to create a new shape specification offset from an existing one, which can be used to create cottices.

## The Shape Environment

Becuase ordinaries and divisions usually<sup>(1)</sup> occupy the same position on the field of the shield we define a notional region on which they are drawn, which is 1000 units wide by 1200 units tall. The shape may extend beyond the boundaries of thie region but the final shape will be clipped to the field of the shield.

<sup>(1)</sup> Ordinaries can be _enhanced_ or _abased_ but this is a simple translation in Y.

## Shape Specification

A shape is defined by a starting point reprseented by X and Y coordinates and a series of connected edges represented by vectors consisting of a direction and a length. To keep things simple (at the cost of reducing some functionality) vector directions are restricted to multiples of 45 degrees and are represented by a letter from A to H, as shown in the diagram below.

![Vector Directions](https://drawshield.net/include/docs/shape-spec.png)

Note that if you consider the direction of travel then the "inside" of the shape that you want to draw is on the right hand side, the "outside" is on the left hand side. Or you can just recall the diagram above and remember always to work around your shape in a clockwise direction.

Let us consider a very simple example and try to describe a _fess_, which we want to be horizontal bar 300 units high and positioned vertically in the center of the field - for a plain fess we are aiming for something like:

![Plain Fess](https://drawshield.net/include/docs/fess-plain.png)

(In the diagram the thicker lines are spaced 100 "units" apart, the thinner lines 50 "units" - you can create this for yourself whenever required by specifying the "fake" ordinary _grid_ which can take any plain colour).

So we need to describe the outline of this shape, using the directions from the diagram above, in a clockwise fashion. We can start at any point, I have chosen to start at the top left of the shape, so we start the shape specification with X-100Y350. 

WAIT! Why not start at X0? This is related to the _fimbriation_ of ordinaries, where they are separated from the field by a coloured edge. This is achieved in SVG by using the "stroke" attribute set to a reasonable width and to the desired colour. But recall that fimbriation separates the shape from the *field*, not the edge of the shield. I.e. we only want to see fimbriation on the top and bottom edges. SVG doesn't support different strokes on path elements so we cheat and put the ends outside of the field. They are still given a stroke but since the final shape is clipped to the shape of the shield we don't see them, and get the proper fimbriation we require. You will find that most ordinaries use this trick and hence extend beyond the boundaries of the field.

So we have our start point at X-100Y350, we then need to use our vectors to describe our route around the shape. This is quite straightforward, looking at our vector diagram we see that we need to go in direction "A" for 1200 units (100 to the edge of the field, 1000 across the field and 100 beyond the further edge). Then in direction "c" for 300 units, "E" for 1200 and finally "d" for 300 units brings us back to the start point. You can see the complete route in the diagram below.

![Fess Shape Specification example](https://drawshield.net/include/docs/fess-example.png)

Thus our shape specification for a fess is *X-100Y350A1200c300E1200d300*

A couple of obvious questions:

1) Do we have to always end at the start point? No - the final path is always automatically closed, but it is good practice to provide a closed shape specification anyway.

2) Why are some of the vector directions given in lower case? Becuase they are clipped away, we never see them, hence there is no point applying a variant edge to them, e.g. if the fess is _wavy_ we only need to draw the wavy edge on top and bottom, not on the ends, so we specify those in lower case. Lower case vectors are always just drawn with straight path segments.

So now we have our shape specification, we need to turn this into an SVG path, based on the set of vector directions we have been given and a description of the type of edge (_plain_, _wavy_, _arched_, etc).

## The Edge Variant Specification

(In the discussion below, and the associated code I tend use the terms "edge" and "linetype" interchangeably, they both mean the same thing)

Here are some examples of variant edges:

Linetype Name | Example
Wavy|![Wavy](https://drawshield.net/catalog/edges/common//wavy.png)
Angled|![Angled](https://drawshield.net/catalog/edges/common//angled.png)
Arched|![Arched](https://drawshield.net/catalog/edges/common//arched.png)
Nowy|![Nowy](https://drawshield.net/catalog/edges/common//nowy.png)
Escartelly|![Escartelly](https://drawshield.net/catalog/edges/common//escartelly.png)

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

Angled|Nowy
Angled|![Angled](https://drawshield.net/catalog/edges/common//angled.png)|![Nowy](https://drawshield.net/catalog/edges/common//nowy.png)

Dancetty | Engrailed
![Dancetty](https://drawshield.net/catalog/edges/common//dancetty.png)|![Engrailed](https://drawshield.net/catalog/edges/common//engrailed.png)

## Related Function Calls

The Shape Specification is actually quite a useful format, and over time I have written a few helpful functions that use it.

`function makePath2 ( $shapeSpec, $lineType, $size = 60 )` takes a shape specification as a string, the name of the linetype and optional size and returns a guaranteed valid value that can be placed directly in the "d" attribute of an SVG path element. This is main use of Shape Specifications, returning any of the 70+ major oridinaries and divisions with any of 30+ edge variations, and takes into account flag heights. The horrible, horrible code that does is all contained in `linetypes.inc`.

`function makeVoid ( $spec, $lineType = 'none', $featureSize = 50, $offsetSize = 30 )` like makePath2, returns a "d" value but with the inside "cut away" to create a _voided_ version of the shape. offsetSize is basically how "thick" the remaining part of the original shape is.

`function createCotise($spec, $num, $lineType)` Given a shape spec create either a first, second or third _cottice_, i.e. an "outer" shape like a voided, enlarged version of the shape specification, drawn with any variant edge type (which can different to that of the main shape, and to any other cottice). In the interest of confusion, this function actually returns a complete path element.

These last two functions live in `ordinaries.inc` as they are mainly used on ordinaries.


## Excuses and Apologies

There are probably better ways of doing all of this. It is something that started out fairly simply 10 years ago and has had extra complexity bolted on to it as I found out more about heraldry and the quirks and tricks needed to replicate heraldic practice. Sorry about that.

