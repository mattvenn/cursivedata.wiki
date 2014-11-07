The core of the system is the pipeline. See [[overview]] for a picture.

Each pipeline has a reference to a [[DataStore]] object.

When a [[DataStore]] object gets new data in, it wakes up it's associated Pipeline to see if there is enough data to run.

When the pipeline is updated, it fetches the [[DataStore]], the [[Generator]] and the generator's parameters and state. If the generator has enough data to run, it does and the resulting image is added to the [[Endpoint]].

# Controls

## Autosize

Autosize will choose the largest drawing size the chosen endpoint can use. For a robot, this will be substantially smaller than the actual dimensions of the robot.

## Update Size

You can set the width and height of the output drawing manually (for example your paper size).
After setting, press the `update size` button.

## Update Print Location

### X and Y offset

this moves the drawing in the x and y axis (mm)

### Width

If this is not set to the same as the width of the output, then the drawing will be scaled.

## Example

I have an 800mm robot, but I'm using an A3 sheet in portrait. I want to leave a border so my final drawing should be 250mm square. 

I press `auto size` to find the drawable size of the robot. In my case it's 380mm by 405mm. To find how much I have to shift the drawing, I subtract 250 from 380 to get 130. Divide by 2 and I need to set x offset to 65mm. I want some space at the top of the paper, so I try 100mm for y offset.

*confusing* The size of the output drawing is set in the top width. The width later down in the control settings should really be called scale. I set them both to 250mm so there is no scaling. If I set the first to 250mm, but the second to 125mm then even if my generator tries to draw a 250mm wide line, it will be halved because of the scaling.
