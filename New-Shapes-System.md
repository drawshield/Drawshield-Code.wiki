Defining New Shapes
===================

You can define a new shape using the `MutableShape` object.

The following example defines a rectangle:

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->line_to(new ShieldPos(800, 400))
    ->line_to(new ShieldPos(800, 600))
    ->line_to(new ShieldPos(200, 600))
    ->line_to(new ShieldPos(200, 400))
    ->close()
;
```
Nothing too special:

![Screenshot_20210329_200818](https://user-images.githubusercontent.com/2465791/112880498-cd793b80-90ca-11eb-91d7-ad97d47585e8.png)

If you want, you can give coordinates as separate x, y values instead of `ShieldPos` objects:

```php
$shape
    ->move_to(200, 400)
    ->line_to(800, 400)
    ->line_to(800, 600)
    ->line_to(200, 600)
    ->line_to(200, 400)
    ->close()
;
```

You can also provide coordinates relative to the last position, by passing `true` as a last argument
```php
$shape
    ->move_to(200, 400)
    ->line_to(600, 0, true)
    ->line_to(0, 200, true)
    ->line_to(-600, 0, true)
    ->line_to(0, -200, true)
    ->close()
;
```

Finally, for straight line you can use these functions:
```php
$shape
    ->move_to(200, 400)
    ->horizontal(600, true)
    ->vertical(200, true)
    ->horizontal(-600, true)
    ->vertical(-200, true)
    ->close()
;
```

If you are familiar with [SVG path specs](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d#path_commands),
you'll recognize that the functions used to specify the path correspond to the SVG commands.

Loading from SVG
------------------------

You can load a SVG path string as follows:

```php
$shape = SvgDParser::parse_d("M 200,400 L 800,400 800,600 200,600, 200,400 Z");
```

The above is equivalent to the previous example.


Rendering to SVG
-----

You can build a SVG `<path>` with one of these methods:

```php
// Just the d attribute
$shape->to_svg_d();

// The <path> element
$shape-->to_svg_path([
    "fillrule" => "evenodd",
    "fill" => "#3250b0",
]);
```


Modifying the Path
--------

There are a couple of functions that modify the path once created:

```php
// Translate all points
$shape->translate(new ShieldPos(100, 50));
// Scale points (around (0, 0))
$shape->scale(2, 1.5);
// Reverse the order of the points
$shape->reverse();
```

Sub-Paths
-----

A `MutableShape` corresponds to a SVG `<path>` element, as such it can contain multiple disjointed shapes, for example when you need multiple elements, to add holes, and such.

You can access these sub-paths like follows:

```php

$shape
    ->move_to(new ShieldPos(200, 400))
    ->line_to(new ShieldPos(450, 400))
    ->line_to(new ShieldPos(450, 600))
    ->line_to(new ShieldPos(200, 600))
    ->line_to(new ShieldPos(200, 400))
    ->close()
// close / move_to will start a new sub shape
    ->move_to(new ShieldPos(550, 400))
    ->line_to(new ShieldPos(800, 400))
    ->line_to(new ShieldPos(800, 600))
    ->line_to(new ShieldPos(550, 600))
    ->line_to(new ShieldPos(550, 400))
    ->close()
;

$shape->sub_paths()[0]; // The rectangle to the left
$shape->sub_paths()[1]; // The rectangle to the right
```

This is what the shape defined above looks like:

![Screenshot_20210329_222640](https://user-images.githubusercontent.com/2465791/112895966-1a1a4200-90de-11eb-847c-2301722c50cf.png)

### Modifying Sub-Paths

Each sub path can be transformed independently:


```php
$shape->sub_paths()[0]->translate(new ShieldPos(100, 50));
```

You can create deep copies of a path by cloning them:

```php
// Clone one of the sub-paths
$new_path = clone $shape->sub_paths()[0];
// transform the clone (won't affect the original
$new_path->translate(new ShieldPos(0, 300));
// add the new sub-path to the shape
$shape->add_path($new_path);
```

Sub paths also allow creating offset paths (meaning a path which has been grown or shrunk by a given amount).
This is useful for then you need to create hollow shapes:

```php
// Same rectangle as above
$shape = SvgDParser::parse_d("M 200,400 L 800,400 800,600 200,600, 200,400 Z");
// Offset the path, negative means shrink
$hole = $shape->sub_paths()[0]->offset_copy(-50);
// Reverse the points in the hole to satisfy the 'evenodd' fill rule
$hole->reverse();
// Add the new sub-path to the main shape
$shape->add_path($hole);
```

![Screenshot_20210329_225121](https://user-images.githubusercontent.com/2465791/112898616-569b6d00-90e1-11eb-9902-a9057aa4548b.png)

Tagging Segments
-------------

When you apply edge styles, you need to ensure the shape is tagged correctly so the various patterns are displayed correctly.

When the edge pattern is applied to a shape, the shape will be split into segments based on where the tags are.

### NORMAL

This is the default, the pattern is applied to the outside of the shape.

If you don't add tags, every sub-path corresponds to a single `NORMAL` segment

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->line_to(new ShieldPos(800, 400))
    ->line_to(new ShieldPos(800, 600))
    ->line_to(new ShieldPos(200, 600))
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("rayonny");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 100, 100);
```

Applied pattern, with the original shape highlighted in orange:
![bez](https://user-images.githubusercontent.com/2465791/112953466-cb9c9000-913d-11eb-80af-2db3a43b781e.png)

In the example above the pattern size (`100`) fits nicely within the size of the edges but let's see what happens when we change its size to `70`:

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->line_to(new ShieldPos(800, 400))
    ->line_to(new ShieldPos(800, 600))
    ->line_to(new ShieldPos(200, 600))
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("rayonny");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 70, 100);
```
![bez](https://user-images.githubusercontent.com/2465791/112953894-2a620980-913e-11eb-923a-2c60a4ba2e24.png)

Now the pattern looks off around the corners because the whole rectangle is a single segment.

We can tag multiple `NORMAL` segments to make sure the patterns ends at each corner:

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("rayonny");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 70, 100);
```

Below the end points of each segment have been highlighted with black dots.
![bez](https://user-images.githubusercontent.com/2465791/112954286-8af14680-913e-11eb-9361-8d73e9683db1.png)

### PLAIN

This marks segments that shouldn't have the pattern applied to them.

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("rayonny");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 70, 100);
```

![bez](https://user-images.githubusercontent.com/2465791/112955053-516d0b00-913f-11eb-9778-8e319086df23.png)

### STRAIGHT

Some edge shapes are applied to the whole length of the segment, these need special tagging as not all shapes are fit for such patterns.

Note that while you can have details in a `STRAIGHT` segment, it will be treated as a straight line by these patterns.

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::STRAIGHT)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("arched");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 70, 100);
```

The pattern only applies to the top edge because it's the only one that is marked as `STRAIGHT`.
![bez](https://user-images.githubusercontent.com/2465791/112955507-c9d3cc00-913f-11eb-9872-2af888d6fcf1.png)

### MIRROR

Flips the direction of the pattern.

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::MIRROR)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::MIRROR)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("rayonny");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 70, 100);
```

Note how the pattern goes on the inside of the rectangle, rather than the outside
![bez](https://user-images.githubusercontent.com/2465791/112956187-7ada6680-9140-11eb-873e-db3941d91c0a.png)

### SYMMETRICAL

Many edge patterns have some symmetry to them, with the same shape alternating between the inside and outside of the modified shape.

By default they just repeat the pattern to fill the length of a segment:

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("erable");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 100, 100);
```

![bez](https://user-images.githubusercontent.com/2465791/112956670-fd632600-9140-11eb-9c8c-ae4bf83187ea.png)

If you tag a segment as `SYMMETRICAL` such patterns will end on the same side of the shape as they started:

```php

$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::SYMMETRICAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::SYMMETRICAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("erable");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 100, 100);
```

![bez](https://user-images.githubusercontent.com/2465791/112957104-6b0f5200-9141-11eb-9f5f-169cc4dcb70a.png)


### UNDERSIDE

Patterns related to _embattled_ should only be drawn on the "upper" edges of an ordinary, or they otherwise need to be drawn differently based on whether it's an "upper" or "lower" edge.

You can mark these edges with `UNDERSIDE`.

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::NORMAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::UNDERSIDE)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;

// Apply the edge style into a new shape called $modified
$edge = EdgeType::load("cupolaed");
$compiled = $shape->compile();
$modified = new MutableShape();
$edge->apply($compiled, $modified, 100, 100);
```

![bez](https://user-images.githubusercontent.com/2465791/112957915-36e86100-9142-11eb-8a57-2ad843e209c5.png)


### Combining Flags

Some flags can be combined together to accomodate different pattern types.

```php

$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(200, 400))
    ->tag_segment(BezierSegmentFlags::STRAIGHT|BezierSegmentFlags::SYMMETRICAL)
    ->line_to(new ShieldPos(800, 400))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(800, 600))
    ->tag_segment(BezierSegmentFlags::UNDERSIDE|BezierSegmentFlags::STRAIGHT|BezierSegmentFlags::SYMMETRICAL)
    ->line_to(new ShieldPos(200, 600))
    ->tag_segment(BezierSegmentFlags::PLAIN)
    ->line_to(new ShieldPos(200, 400))
    ->close()
;
```

![bez](https://user-images.githubusercontent.com/2465791/112958661-ff2de900-9142-11eb-8801-e0ce6dbeccb8.png)
![bez](https://user-images.githubusercontent.com/2465791/112958835-21c00200-9143-11eb-8979-5ed733e37482.png)
![bez](https://user-images.githubusercontent.com/2465791/112958916-3603ff00-9143-11eb-94dc-5fe00bfeaae9.png)


Caveats
----------

* You must specify the path in clockwise order for the pattern to be applied correctly. If you have a counter-clockwise path, you can call `->reverse()` to fix it. You can use counter-clockwise sub paths to add "holes" to your shape.
* Make sure to close your paths or some artifacts might appear when applying edge effects
* Not all of SVG is supported, most notably there is no support for "smooth" commands and elliptical arcs.

Compiled Shapes
======

The patterns need to be applied to compiled shapes, a compiled shape cannot be modified (but you can still modify the original shape) and they allow extracting some useful information, for example positions along the path:

```php
$shape = new MutableShape();
$shape
    ->move_to(new ShieldPos(50, 50))
    ->cubic_to(new ShieldPos(100, 400), new ShieldPos(300, 300), new ShieldPos(450, 450))
;
$compiled = $shape->compile();

$sub_path = $compiled->sub_paths()[0];
$p1 = $sub_path->point_at_length($sub_path->length() / 3);
$p2 = $sub_path->point_at_length($sub_path->length() * 2 / 3);
```

![bez](https://user-images.githubusercontent.com/2465791/112962189-65683b00-9146-11eb-8533-a33fb2c61e21.png)


Compiled shapes also clean up residual dummy sub-paths, such as those created when calling `->close()` on a Mutable Shape.
As a rule of thumb, you should use `MutableShape`s to define and modify the shape and `CompiledShape` for rendering.

Defining New Edge Effects
===========

Edge effects are defined as SVG files under `svg/edges`. 

Styling information (like color, stroke width, and similar) are discarded and only the shape of the first `<path>` element is considered.

You can tag metadata on the `<path>` element to tell give drawshield certain options on how to handle the edge pattern.

Metadata is provided using attributes in the form `data-srawshield-(name)="(value)"` in the tables below only the `(name)` part of the attribute is shown, for simplicity.

Common Metadata
-------------------

Name | Values | Default | Description
----|---|---|---
`flip-y` | `0`\|`1` | `0` | If `1`, flips the y coordinates before loading the shape
`reverse` | `0`\|`1` | `0` | If `1`, reverses the order of the points before loading the shape
`type` | `repeating`\|`full` | `repeating` | Type of pattern (See below)

Full length patterns
-------

For these patterns, the given shape is stretched to cover the whole segment.


Repeating Patterns
-----------

For these patterns, the given shape is scaled to fit the feature size and repeated along the segments.

Name | Values | Default | Description
----|---|---|---
`reverse-behaviour` | `normal`\|`flip`\|`plain` | `normal` | See "Embattled" below.
`symmetrical` | `0`\|`1` | `0` | If `1`, the pattern can be cut in half to better align it on `SYMMETRICAL` segments
`scale-x` | _number_ | `1` | How much to scale the pattern based on the feature size (along the path)
`scale-x` | _number_ | `1` | How much to scale the pattern based on the feature size (along the path normal)


### Embattled

Embattled patterns need to look different on "upper" and "lower" edges, so they need metadata on how to handle `UNDERSIDE` segments. This is done with `reverse-behaviour`:

* `normal` Treat `UNDERSIDE` like `NORMAL` (this is the default)
* `reverse` Treat `UNDERSIDE` like `REVERSE`
* `plain` Treat `UNDERSIDE` like `PLAIN`
