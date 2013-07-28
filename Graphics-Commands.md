# Overview

This page is an overview of the graphics commands available when making Generators. We're using the [pysvg](http://codeboje.de/pysvg/) library, so generally anything which is possible there can be done here.

# What do you get?

The input to the drawing routine is a drawing object along with data, parameters and internal state. See [Creating a Generator](https://github.com/mattvenn/cursivedata/wiki/Creating-A-Generator) for how to use data, parameters and state.

The drawing object contains:
* **doc**, a PySVG document. You can use drawing.doc.addElement to add elements to this by hand if you want, and you can also access document properties.
* **shapes**, a PySVG shape builder. See below for the things it can do.



# ShapeBuilder

You can find the source [here](https://code.google.com/p/pysvg/source/browse/trunk/pySVG/src/pysvg/builders.py)

Typical usage:
`rect = drawing.shapes.createRect( x, y, width, height ...) 
drawing.doc.addElement( rect )
`

## Available commands
* createCircle(self, cx, cy, r, strokewidth=1, stroke='black', fill='none')
* createEllipse(self, cx, cy, rx, ry, strokewidth=1, stroke='black', fill='none')
* createRect(self, x, y, width, height, rx=None, ry=None, strokewidth=1, stroke='black', fill='none') rx and ry are corner radii.
* createPolygon(self, points, strokewidth=1, stroke='black', fill='none') points: string in the form "x1,y1 x2,y2 x3,y3"
* createPolyline(self, points, strokewidth=1, stroke='black') points: string in the form "x1,y1 x2,y2 x3,y3"
* createLine(self, x1, y1, x2, y2, strokewidth=1, stroke="black")
* convertTupleArrayToPoints(self, arrayOfPointTuples) (convert an array of tuples (x,y) into a string suitable for createPolygon or createPolyline)