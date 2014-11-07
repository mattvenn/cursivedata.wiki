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

You have an 800mm robot, but you're using an A3 sheet in it hanging portrait. You want to leave a border so you want the output to be a 250mm square. 

Press `auto size` to find the drawable size of the robot. In my case it's 380mm. 380 - 250 = 130mm. So to find how much of an X shift I need, I divide this by 2 to get 65mm. Then I choose to lower the drawing by 100mm. 