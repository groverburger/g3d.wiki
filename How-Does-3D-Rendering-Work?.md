# 3D Rendering Basics

Everything that is rendered using a GPU is made up of polygons, and is rendered using a shader.<br/>
In Love, even these 2D sprites and shapes are made up of polygons, and are rendered using simple shaders that Love already has implemented for you.<br/>
g3D simply uses Love's built-in Mesh object and adds Z-coordinates, using a custom shader to render these 3D models onto the screen.

## Into to Shaders

Each shader is made up of two main components, the Vertex Shader and the Fragment Shader.<br/>
The vertex shader code is run for every vertex in the polygon that is being rendered, and then fragment shader code is run for every pixel in the polygon that is being rendered.<br/>
Because the GPU computes everything in parallel, the only thing that these shaders know when they are being run is their current position and any custom data that is fed to them by you.<br/>
From this, the fragment shader spits out a color and that color is what is rendered on the screen.

For context, Love's default shader looks something like this:
```lua
MeshShader = LG.newShader [[
    #ifdef VERTEX
        vec4 position(mat4 transform_projection, vec4 vertex_position)
        {
            return transform_projection * vertex_position;
        }
    #endif

    #ifdef PIXEL
        vec4 effect(vec4 color, Image tex, vec2 texcoord, vec2 pixcoord)
        {
            return vec4(Texel(tex, texcoord));
        }
    #endif
]]
```

## The Three Musketeers

There are three ingredients to making a 3D shader:
- Model Matrix
- View Matrix
- Projection Matrix

The Model Matrix specifies the transformations applied to the current model being rendered. This can include its position, rotation, and scale.<br/>
The View Matrix specifies where the camera is and where it's looking.<br/>
The Projection Matrix specifies the camera's near clip plane, far clip plane, FOV, and aspect ratio.

## Putting It All Together

The trick for turning a 3D point into a 2D point correctly is to multiply these matrices and that 3D point in this order in the vertex shader:
```
projectionMatrix * viewMatrix * modelMatrix * vertex_position;
```

Therefore, a 3D shader in Love would look like this:
```lua
MeshShader = LG.newShader [[
    uniform mat4 projectionMatrix;
    uniform mat4 modelMatrix;
    uniform mat4 viewMatrix;

    #ifdef VERTEX
        vec4 position(mat4 transform_projection, vec4 vertex_position)
        {
            return projectionMatrix * viewMatrix * modelMatrix * vertex_position;
        }
    #endif

    #ifdef PIXEL
        vec4 effect(vec4 color, Image tex, vec2 texcoord, vec2 pixcoord)
        {
            return vec4(Texel(tex, texcoord));
        }
    #endif
]]
```

That's it!


All g3d adds on top of this one more thing to its shader to make `love.graphics.setColor()` work correctly, and convenient functions for working with the Camera and Models.
