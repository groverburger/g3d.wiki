The current release of g3d no longer offers collision detection built-in, instead focusing only on making 3D rendering as simple as possible. The next release of g3d will probably have collisions, though. You can take a look at the `collisions.lua` file on the main branch right now, if you want.

The [CPML library](https://github.com/excessive/cpml) has a very nice 3D collision API, as well as many other various math functions. This is my top recommendation.

The [3DreamEngine](https://github.com/3dreamengine/3DreamEngine) also has good collision code, however it would take some tweaking to get working with g3d.

Mozilla has a [nice article](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_collision_detection) on basic 3D collision detection.

For arbitrary convex polygons, the GJK algorithm works well. A Roblox Lua implementation can be found [here](https://github.com/idiomic/GJK-3D-Intersection/blob/master/GJK.lua), little modification would be required to make it work with g3d.
