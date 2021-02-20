# Collision

A new feature in g3d version 1.3<br>
Adds functions to the Model class which allow it to perform some basic collision detection.
<br>
### Note!
None of these collision functions do not take a Model's rotation into account!<br>
They do however account for scale and position.
<br>
<br>
<br>

## Model:getDistanceFrom(x, y, z)

Returns a number representing how far away the given point is from the Model's center (origin).

## Model:generateAABB()

Generates an Axis-Aligned Bounding Box (AABB) for the model, and returns it.<br>
This is called automatically when Models are created.<br>

## Model:isIntersectionAABB(otherModel)

Detects whether the two models have intersecting AABBs.<br>
Returns either true or false.<br>

## Model:isPointInsideAABB(x, y, z)

Detects whether the given point is inside the model's AABB.<br>
Returns either true or false.<br>

<br>
<br>
<br>

# Standard Collision Detection Return Format

All the following collision functions return their data in the same format:
`collisionLength`, `x`, `y`, `z`, `nx`, `ny`, `nz`

If no collision was detected, all of these variables will be `nil`.
Otherwise, they will all be numbers.

## Model:rayIntersection(src_x, src_y, src_z, dir_x, dir_y, dir_z)

Detects whether the ray specified intersects any of the triangles in the model.<br>
Returns with standard collision detection return format.<br>

Arguments:
- `src_x`
    - a number representing the first x coordinate of the ray
- `src_y`
    - a number representing the first y coordinate of the ray
- `src_z`
    - a number representing the first z coordinate of the ray
- `dir_x`
    - a number representing the second x coordinate of the ray
- `dir_y`
    - a number representing the second y coordinate of the ray
- `dir_z`
    - a number representing the second z coordinate of the ray

## Model:sphereIntersection(src_x, src_y, src_z, radius)

Detects whether the sphere specified intersects any of the triangles in the model.<br>
Returns with standard collision detection return format.<br>

Arguments:
- `src_x`
    - a number representing the x coordinate of the sphere
- `src_y`
    - a number representing the y coordinate of the sphere
- `src_z`
    - a number representing the z coordinate of the sphere
- `radius`
    - the radius of the sphere

## Model:closestPoint(src_x, src_y, src_z)

Finds the closest point on the triangles of the model to the point specified.<br>
Returns with standard collision detection return format.<br>

Arguments:
- `src_x`
    - the x coordinate of the point
- `src_y`
    - the y coordinate of the point
- `src_z`
    - the z coordinate of the point

## Model:capsuleIntersection(tip_x, tip_y, tip_z, base_x, base_y, base_z, radius)

Detects whether the capsule specified intersects any of the triangles on the model.<br>
Returns with standard collision detection return format.<br>

Arguments:
- `tip_x`
    - a number representing the x coordinate of the capsule's tip
- `tip_y`
    - a number representing the y coordinate of the capsule's tip
- `tip_z`
    - a number representing the z coordinate of the capsule's tip
- `base_x`
    - a number representing the x coordinate of the capsule's base
- `base_y`
    - a number representing the y coordinate of the capsule's base
- `base_z`
    - a number representing the z coordinate of the capsule's base
- `radius`
    - the radius of the capsule

## Model:rayIntersectionAABB(src_x, src_y, src_z, dir_x, dir_y, dir_z)

Exactly like `Model:rayIntersection`, except it detects collisions between the ray and the Model's AABB instead of its mesh.<br>
This function can be much more efficient than `Model:rayIntersection`<br>
Returns with standard collision detection return format.<br>

Arguments:
- `src_x`
    - a number representing the first x coordinate of the ray
- `src_y`
    - a number representing the first y coordinate of the ray
- `src_z`
    - a number representing the first z coordinate of the ray
- `dir_x`
    - a number representing the second x coordinate of the ray
- `dir_y`
    - a number representing the second y coordinate of the ray
- `dir_z`
    - a number representing the second z coordinate of the ray
