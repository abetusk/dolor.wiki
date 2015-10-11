Dolor Level Creation
===

Dolor levels are JSON files as produced by `tiled`.  As of this writing, there are **5 main components**, each as a `tiled` layer.  They are:

* `bottom` layers
* `height` layers
* `top` layers
* `collision.top` and `collision.bottom` layers
* `meta` layers

There can be multiple `bottom` layers with different `.(-?\d+)` extensions.  For example (`bottom.-1` and `bottom.-2`).  The negative `bottom` layers are rendered before the `bottom` layers.  The positive `bottom` layers are rendered after the `bottom` layer.

the Order of rendering is:

* `bottom.(-\d+)`
* `bottom`
* `bottom.(\d+)`
* `height` underneath player
* player
* `height` above player
* `top`

For walking, `collision.bottom` and `collision.top` are both considered.  For sword and arrow attacks, only the `collision.top` layer is considered.

The `meta` allows for other miscellaneous component placement, like initial enemy placement, player placement, etc.
