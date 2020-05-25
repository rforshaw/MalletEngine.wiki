Rendering content to the screen is done with a Draw object, this object can be considered a handle to rendering state.

Assistance classes such as DrawAssist can be used to retrieve data from the handle, or to set data on the handle.

When you create a draw object it is not automatically added to the rendering pipeline. To render, you must add the handle to a DrawDelegate. This delegate can be requested from the renderer.

When the DrawDelegate is shutdown all draw handles are removed.

A draw object is a handle that references state, the draw object contains no functions to directly modify the state it represents.

This allows the renderer to implement their own custom draw objects, and assistance classes.