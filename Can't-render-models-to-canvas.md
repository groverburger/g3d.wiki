If you try to render models to a canvas, it most likely won't work.<br/>
Instead of `love.graphics.setCanvas(yourCanvasHere)`, use `love.graphics.setCanvas({yourCanvasHere, depth=true})`.


This trick was added in Love 11.0, and is documented at the bottom of [this page](https://love2d.org/wiki/love.graphics.setCanvas). Using this new syntax enables depth testing on the canvas, and will most likely fix your problem.