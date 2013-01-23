THE FUTURE:

The [[endpoint]] knows how big it is; whether it is a physical robot or an animated image for a webpage.
The endpoint's output SVG preview pictures show how the actual drawing will look when scaled and placed on the endpoint.

[[pipelines]] have their own dimension, that of the SVG canvas that the [[generator]] is drawing on.
The pipeline's output SVG preview pictures show the output of the generator.

The [[generator]] can get the size of their canvas via the SVG document or from their parent pipeline.

When a pipeline is attached to an endpoint we can choose some scaling and placement options:
* scale as large as drawable
* scale to 1:1 
* scale to a fixed percentage or dimension (mm)
* move to a fixed place (mm)

All of the above depend on the endpoint being able to fit the drawing in. In the case of a robot endpoint, the endpoint will take care of margins to ensure the drawing goes to the right place.