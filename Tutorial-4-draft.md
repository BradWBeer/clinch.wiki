# From 2D to 3D

In order to move from our 2D world into a 3D world, we have a bit work to do. First, we need to move from an orthogonal projection to a perspective one. Second, we need to add shading to our, well, shader. Lastly, we need to create entities which actually have a third dimension. This mean making more than one triangle. 

Before starting any project, we should decide what we want to accomplish. Let's make a spinning cube where each side is a different color. 

Let's start by changing our projection matrix. In the window-size-callback change the projection-matrix to this:

    (setf lens (clinch::make-perspective-transform (clinch:degrees->radians 65) (/ width height) .25 100))

This should give us a 65 degree wide view. Next, we are making a cube, which is a closed shape, we don't need to draw the backsides of our triangles. To do this change add :cull-face to our gl:enable line:

    (gl:enable :blend :depth-test :line-smooth :point-smooth :polygon-smooth :texture-2d :cull-face)

