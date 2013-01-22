The core of the system is the pipeline. See [[overview]] for a picture.

Each pipeline has a reference to a [[DataStore]] object.

How/when does the pipeline get executed?

When the pipeline is updated, it fetches the [[DataStore]], the [[generator]] and the generator's parameters and state. If the generator has enough data to run, it does and the resulting image is added to the [[endpoint]].
