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

So we need to describe the outline of this shape, using the directions from the diagram above, in a clockwise fashion

