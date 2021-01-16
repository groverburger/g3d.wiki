Your Camera's aspect ratio is most likely wrong. Look into the documentation for [[Camera]], and make sure that your Camera's aspect ratio is equal to your game's view width divided by your game's view height. This most of the time means that you want your Camera's aspect ratio to be `love.graphics.getWidth()/love.graphics.getHeight()`.

So, a typical solution is adding this code to your `main.lua`, or whenever the window size is changed:
```lua
function love.resize(w,h)
    Camera.aspectRatio = love.graphics.getWidth()/love.graphics.getHeight()
    G3DShader:send("projectionMatrix", GetProjectionMatrix(Camera.fov, Camera.nearClip, Camera.farClip, Camera.aspectRatio))
end
```