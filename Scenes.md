# Overview
Scenes are the basic component of ss3d. A scene stores many things essential to a 3d experience, such as the camera, the models in the scene, and the illumination data. 

# Constructor
- `Engine.newScene()`

Returns a reference to a new Scene object.

# Properties

- `ambientLight`

Number between 0 and 1 representing the darkest a surface will be when no light reaches it.

- `ambientVector`

A table of three numbers {x,y,z} forming a normalized vector. This vector represents what direction the Scene will be illuminated from, globally.

# Functions
- `Scene:addModel(model)`

Adds the model passed in as an argument to the Scene's modelList. The scene will now attempt to render this model when render is called. Returns a reference to the given model.

- `Scene:removeModel(model)`

Attempts to remove the given model from the Scene's modelList. Will not remove all instances, only the first one found. Returns true if an instance was found and removed, false otherwise.

- `Scene:resize(width, height)`

Will change the Scene's render output size to the new width and height given. Useful to call when the game window is resized.

- `Scene:render()`

Useful to be called in `love.draw`. Will attempt to render all models in the Scene from the perspective of the Scene's camera. The resulting image will be stored in the Scene's `threeCanvas` and draw it to the screen.

- `Scene:renderFunction(function, (optional) drawArgument)`

Useful to be called in `love.draw`. The first argument is a function that specifies what should be drawn to the screen. This is used to safely render traditional LOVE2D 2D elements to the screen, and is useful for drawing HUDs in 3D games. The resulting image is stored to the Scene's `twoCanvas`. The second optional boolean argument represents whether the `twoCanvas` should be immediately drawn to the screen.

