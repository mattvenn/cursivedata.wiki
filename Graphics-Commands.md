# Overview

This page is an overview of the graphics commands available when making Generators. We're using the [pysvg](http://codeboje.de/pysvg/) library, so generally anything which is possible there can be done here.

# What do you get?

The input to the drawing routine is a drawing object along with data, parameters and internal state. See [Creating a Generator](https://github.com/mattvenn/cursivedata/wiki/Creating-A-Generator) for how to use data, parameters and state.

The drawing object has a collection of commands to build your drawing. This list will probably expand over time:

* `rect(self,x,y,width,height,strokewidth=1,transform=None,id=None)`
    * draws a rectangle with the given coordinates
* `circle(self,x,y,radius,transform=None,id=None)`
    * draws a circle with the given coordinates
* `line(self,x1,y1,x2,y2,strokewidth="1")`
    * draws a line
* `text(self,content,x,y,size=10,family="Helvetica",transform=None,id=None)`
    * draws the given text
* `tl_text(self,content,margin=5,size=10,family="Helvetica")`
    * draws the given text in the top left corner, with the given margin
* `bl_text(self,content,margin=5,size=10,family="Helvetica")`
    * draws the given text in the bottom left corner, with the given margin
* `get_grid(self,nx=None,ny=None )`
    * gets a grid object (see below)
* `dc(self,coord)`
    * turns a number into a document coordinate - you only need this if you're making your own drawing elements
*  `get_time_format`
    * makes sure all time formats are the same

> Note: most of these commands also take "fill" and "stroke" parameters, which are omitted here as they're not useful for the robots

## Coordinates

Coordinates are milimeters. However, the size of the drawing might change depending on the robot, so it's best to always work relative to the size of the document, i.e. use something like `0.1 * drawing.width` to get a position one tenth of the way across the document.

> If you're calling ShapeBuilder commands, you should wrap your coordinates in `drawing.dc(coord)` to make sure they get turned into the right format.

# Grids

Lots of generators seem to use grids as an organising principle, so there is a grid class to help with that.

`drawing.get_grid(nx,ny)` will give you a grid with the given number of cells in the X and Y direction. If you omit nx or ny, it will make a square grid, and fit as many cells as possible in the unspecified direction. (Although you must specify one or the other!).

The grid is full of Cells. Each cell can give you the top left, bottom right or centre coordinates of that cell. You can access them as:
* `drawing.cell(index)`
    * returns the nth cell in the grid. It will wrap round, so you'll always get a valid cell
* `drawing.cell_xy(x,y) 
    * returns the cell at the given X,Y position

If you ask for a 2x3 grid by calling `drawing.get_grid(2,3)`, you'll get this
<table>
<tr><td></td><td>0</td><td>1</td></tr>
<tr><td>0</td><td>0</td><td>1</td></tr>
<tr><td>1</td><td>2</td><td>3</td></tr>
<tr><td>2</td><td>4</td><td>5</td></tr>
</table>

`drawing.cell_xy(1,2)` returns cell 5, as does `drawing.cell(5)`

Each cell has:
* `cell.tl` returns the x,y coords of the top left of the cell
* `cell.br` returns the bottom right
* `cell.cent` returns the centre point of the cell
These are all tuples (x,y).

To draw a line from the bottom right of cell 0 to the top left of cell 4 in the above table, you could do:
`grid = drawing.get_grid(2,3)
c0 = grid.cell(0)
c4 = grid.cell(4)
drawing.line(c0.br[0],c0.br[1],c4.tl[0],c4.tl[1])`

# Examples

Put some useful examples here

# What if the drawing object commands are not enough?

Mostly, you can use the drawing object's commands to do what you want to do, but sometimes direct access to the underlying objects is helpful. It contains:
* **doc**, a PySVG document. You can use drawing.doc.addElement to add elements to this by hand if you want, and you can also access document properties.
* **shapes**, a PySVG shape builder. See below for the things it can do.


# ShapeBuilder

You can find the source [here](https://code.google.com/p/pysvg/source/browse/trunk/pySVG/src/pysvg/builders.py)

Typical usage:
`rect = drawing.shapes.createRect( x, y, width, height ...) 
drawing.doc.addElement( rect )
`

## Available commands
* `createCircle(self, cx, cy, r, strokewidth=1, stroke='black', fill='none')`
* `createEllipse(self, cx, cy, rx, ry, strokewidth=1, stroke='black', fill='none')`
* `createRect(self, x, y, width, height, rx=None, ry=None, strokewidth=1, stroke='black', fill='none')` 
    * rx and ry are corner radii.
* `createPolygon(self, points, strokewidth=1, stroke='black', fill='none')` 
    * points: string in the form "x1,y1 x2,y2 x3,y3"
* `createPolyline(self, points, strokewidth=1, stroke='black')` 
    * points: string in the form "x1,y1 x2,y2 x3,y3"
* `createLine(self, x1, y1, x2, y2, strokewidth=1, stroke="black")`
* `convertTupleArrayToPoints(self, arrayOfPointTuples)` 
    * (convert an array of tuples (x,y) into a string suitable for createPolygon or createPolyline)