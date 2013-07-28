# Copy an existing generator

Go to http://cursivedata.co.uk/generator/create, where you can choose a generator to start with. If you want to create a new one, just pick any at random.

Give your generator a name, and a useful description. You also need a unique, machine readable name. The machine readable name can only have letters and underscores in (it has to match Python module naming conventions).

# Add some parameters

Try to think through the parameters that your generator will need. You can add more as you go through.

# Write your drawing code

Most of the drawing happens in the `process` routine.

Each time the `process` routine is called, you'll get:
* a Drawing object. See [Graphics Commands](https://github.com/mattvenn/cursivedata/wiki/Graphics-Commands) for how to use this to do the actual drawing.
* a data object. Mostly, you will want to call `get_current` to get the fresh data. This will return a list of points, each of which is a dictionary. Generally, the "value" element has the value of the point (unless it is multidimensional data). So to go through the fresh data, the loop looks like this:

.

    for point in data.get_current():
        val = point.data['value']


* a parameters object. This is a dictionary, with a value for each the parameters you have defined, indexed by the name.
* internal_state. This is also a dictionary, which you can use to store any state you want to between runs. This might be current pen position, how many data points you've processed, other counters etc. Anything you write back to this dictionary will be saved. So, to count how many points you've drawn, you might do:

.

    it = internal_state.get("i",0) #Read in the starting number
    for point in data.get_current():
        it = it+1 #Increment counter
        # Do the drawing
        ...
    #At the end of the process method
    internal_state["i"]=it           #Save the current counter for next time


# Parameters

Parameters are defined in the `get_params` function. This should return a list of dictionaries. Each dictionary must have:
* name: used to extract the parameter when drawing, as well as being displayed on the interface
* description: (just on the interface)
* default: if no value has been set, what should be used?

Currently, all parameters are treated as holding floating point values, although this might change in the future.

# Beginning and ending

The `begin` and `end` methods will be called at the beginning and end of a given drawing. They are useful for things like naming it, adding the date and time, drawing axes etc. You have access to the parameters and internal state objects, so you can do things like "drew X points in Y hours".

# Can the generator run?

The final method is `can_run`. If you are drawing each point individually, you can probably ignore this, and just make sure it returns True. If you want to do things involving multiple points, however, such as averaging, this can be useful.

`can_run` is called with the data, params and internal_state. Based on this, you have to decide if your generator is ready to run.

## Example 1

Suppose you want to draw the average of each 5 points that come in. In that case, you only want the generator to run when there are 5 points in current_data. In this case, you would do:

    def can_run(data,params,internal_state):
        return len( data.get_current() ) > 4

This means that data will build up in the data object until there are 5 points. 'process' will **only** be called when there are 5 points in the current data store, at which point it will do whatever drawing you want, and then clear the current data store.

## Example 2

Maybe instead, you want to draw based on the number of points which have been received in a 15 minute period. This would be:

    def process(drawing, data,params,internal_state):
        val num_points = len( data.get_current )
        # do some drawing
        internal_state["last update"] = <current time>

    def can_run(data,params,internal_state):
        val last_run = internal_state.get("last update", <current time>)
        return last_run <before> <current time minus 15 minutes>

(can't remember the right way to do dates right now!)

# How does the DataStore work?

The DataStore object has two sets of data - current and historic. When data comes in, it goes into the current store. When `process` gets called, all of the data in the the current store gets added to the historic store, and the current store is cleared. This is set up so it is easy to find the new data which needs to be drawn.

You can access the data with:
* `data.get_current()`
* `data.get_historic()`
* `data.get_current_size()`
* `data.get_historic_size()`
