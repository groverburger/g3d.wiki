# Overview
Scenes are the basic component of ss3d. A scene stores many things essential to a 3d experience, such as the camera, the models in the scene, and the illumination data. 

# Constructor
- `Engine.newScene()`

Returns a reference to a new Scene object.

# Properties

- `threeCanvas`

The canvas that is rendered to, and then drawn by `Scene:render()`.

- `ambientLight`

Number between 0 and 1 representing the darkest a surface will be when no light reaches it.

- `ambientVector`

A table of three numbers {x,y,z} forming a normalized vector. This vector represents what direction the Scene will be illuminated from, globally.

- `camera`

The Scene has one Camera object which it will always use when rendering. The camera has a cpml Vector3 `pos`, a cpml Vector3 `angle`, and a transposed cpml matrix `perspective`.
Changing the position of the Camera is as simple as `Scene.camera.pos.x = Scene.camera.pos.x + 1`.

# Functions
- `Scene:addModel(model)`

Adds the model passed in as an argument to the Scene's `modelList`. The scene will now attempt to render this model when render is called. Returns a reference to the given model.

- `Scene:removeModel(model)`

Attempts to remove the given model from the Scene's `modelList`. Will not remove all instances, only the first one found. Returns true if an instance was found and removed, false otherwise.

- `Scene:changeCamera(fov, near, far)`

Changes some values associated with the Scene's camera and recomputes its necessary matrices. Fov is specified in degrees. Near and far refer to the distance of the Camera's near and far clipping planes.

- `Scene:resize(width, height)`

Will change the Scene's render output size to the new width and height given. Useful to call when the game window is resized.

- `Scene:render()`

Useful to be called in `love.draw`. Will attempt to render all models in the Scene from the perspective of the Scene's camera. The resulting image will be stored in the Scene's `threeCanvas` and subsequently drawn to the screen.