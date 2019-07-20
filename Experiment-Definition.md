In carbon, experiments are defined using XML files.

All XML files must start with a root element called `Experiment`. It can have two attributes:

* `name` - Name of the experiment.
* `uuid` - Experiment UUID, used to uniquely identify the experiment on the back-end.

Within the `Experiment` node, you need a `Canvas` node, it can have two attributes:

* `width` - Width in pixels.
* `height` - Height in pixels.

If you do not specify width or height, they will by default be 100% filling the entire screen.

Within the `Canvas` node, you can have a mix of `Section` and `Widget` nodes. `Section` is analogue to `div` element in HTML, `Widget` defines a widget you wish to use.

