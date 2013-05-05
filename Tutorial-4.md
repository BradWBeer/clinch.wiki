## From 2D to 3D ##

In order to move from our 2D world into a 3D world, we have a bit work to do. First, we need to move from an orthogonal projection to a perspective one. Second, we need to add shading to our, well, shader. Lastly, we need to create entities which actually have a third dimension. This mean making more than one triangle. 

Before starting any project, we should decide what we want to accomplish. Let's make a spinning cube where each side is a different color. We'll need some variables to hold the cub data and state:

    (defvar viewport)
    (defvar projection-matrix)

    (defvar node)
    (defvar frame-count)

    ;; shader
    (defvar shader)

    ;; cube entity
    (defvar cube)

Let's start by changing our projection matrix. In the window-size-callback change the projection-matrix to this:

    (setf lens (clinch::make-perspective-transform (clinch:degrees->radians 65) (/ width height) .25 100))

This should give us a 65 degree wide view. Next, since we are making a cube, which is a closed shape, we don't need to draw the backsides of our triangles. To do this change add :cull-face to our gl:enable line:

    (gl:enable :blend :depth-test :line-smooth :point-smooth :polygon-smooth :texture-2d :cull-face)

Now the points of our entity are being transformed properly. Next we need to create a shader which takes our vertex position, color, vertex normal, and a ambient light value and light direction. We'll make this simple and take the dot product of the opposite of the light's direction. This doesn't include specular highlights The ambient light, light intensity and light direction should be uniform across all our vertexes (see what I did there?). Vertices and normals can be handled with special OpenGL attributes. The rest should be named attributes. So let's define them first:

    ;; cube index buffer
    (defvar cube-indices-buffer)

    ;; cube vertexes
    (defvar cube-point-buffer)

    ;; cube normals
    (defvar cube-normal-buffer)

    ;; ambientLight   The lowest amount of light to use. An RGB value.
    (defvar ambientLight '(.2 .2 .2))
 
    ;; lightIntensity The maximum power of the light.    An RGB value.
    (defvar lightIntensity '(.8 .8 .8))

    ;; lightDirection The direction of the light source. An XYZ normal value.
    (defvar lightDirection '(-0.5772705 -0.5772705 -0.5772705))

    ;; vertexColor is the color value of the vertex
    (defvar cube-color-buffer)

Nothing unexpected except the fragmentColor, but we need it to send the proper color to the fragment itself. Now we are ready to create the shading shaders: 

    ;; fragmentColor takes the vertexColors, mixes them by distance and sends them to the fragment shader
    (defvar vertex-shader-source
      "
      #version 120

      uniform   vec3 ambientLight;
      uniform   vec3 lightDirection;
      uniform   vec3 lightIntensity;
      attribute vec3 vertexColor;
      varying   vec4 fragmentColor;

      void main() {
                   gl_Position = ftransform();
    
                   float power = max(dot(-lightDirection,
                                         normalize(gl_NormalMatrix * gl_Normal)),
                                     0);
                   fragmentColor = vec4(vertexColor * (ambientLight + (lightIntensity * power)), 1.0);
      }")

    (defvar fragment-shader-source
      "
    #version 120
    varying vec4 fragmentColor;
    void main() {
                 gl_FragColor = fragmentColor;
            }")

A couple things to notice: One, the light direction is reversed so the dot product (which is a measure of how much two vectors overlap) is correct. Otherwise, the opposite of what we wanted would happen. Second, if the dot product is negative, we ignore it. Otherwise we will have created negative light! In order to tell CLinch about our shader variables, we'll add these uniforms and attributes to the clinch:shader constructor call:

    (setf shader (make-instance 'clinch:shader
                                :name "shader"
                                :vertex-shader-text vertex-shader-source
                                :fragment-shader-text fragment-shader-source
                                :attributes '(("vertexColor" :float))
                                :uniforms   '(("ambientLight" :float)
                                             ("lightIntensity" :float)
                                             ("lightDirection" :float))))


Next we need to create our buffers. We will need and index buffer, a vertex buffer, a normals buffer (for lighting) and a color buffer. Don't worry about the number values, I figured them out manually. In most appliations and games these will be filled in from a file.

  
    (setf cube-indices-buffer  
          (make-instance 'clinch:buffer 
                         :qtype :unsigned-int
	                 :target :element-array-buffer
                         :Stride 1
                         :data '(0  1  2 
                                 2  1  3
                                 4  5  6
                                 6  5  7
                                 8  9 10 
                                 10  9 11
                                 12 13 14 
                                 14 13 15
                                 16 17 18 
                                 18 17 19
                                 20 21 22 
                                 22 21 23)))
  
    (setf cube-point-buffer 
          (make-instance 'clinch:buffer 
                         :Stride 3
                         :data '(-0.5 -0.5  0.5
                                0.5 -0.5  0.5
                               -0.5  0.5  0.5
			        0.5  0.5  0.5
                               -0.5 -0.5 -0.5
                                0.5 -0.5 -0.5
                               -0.5 -0.5  0.5
                                0.5 -0.5  0.5
                               -0.5  0.5 -0.5
                                0.5  0.5 -0.5
                               -0.5 -0.5 -0.5
                                0.5 -0.5 -0.5
                               -0.5  0.5  0.5
                                0.5  0.5  0.5
                               -0.5  0.5 -0.5
                                0.5  0.5 -0.5
                                0.5 -0.5  0.5
                                0.5 -0.5 -0.5
                                0.5  0.5  0.5
                                0.5  0.5 -0.5
                               -0.5 -0.5 -0.5 
                               -0.5 -0.5  0.5 
                               -0.5  0.5 -0.5 
                               -0.5  0.5  0.5)))

    (setf cube-normal-buffer 
          (make-instance 'clinch:buffer 
	                 :Stride 3
                         :data '(0.0 0.0 1.0
                                0.0 0.0 1.0
                                0.0 0.0 1.0
                                0.0 0.0 1.0
                                0.0 -1.0 0.0
                                0.0 -1.0 0.0
                                0.0 -1.0 0.0
                                0.0 -1.0 0.0
                                0.0 0.0 -1.0
                                0.0 0.0 -1.0
                                0.0 0.0 -1.0
                                0.0 0.0 -1.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                1.0 0.0 0.0
                                1.0 0.0 0.0
                                1.0 0.0 0.0
                                1.0 0.0 0.0
                               -1.0 0.0 0.0
                               -1.0 0.0 0.0
                               -1.0 0.0 0.0
                               -1.0 0.0 0.0)))

    (setf cube-color-buffer 
          (make-instance 'clinch:buffer 
                         :Stride 3
                         :data '(1.0 0.0 0.0
                                1.0 0.0 0.0
                                1.0 0.0 0.0
                                1.0 0.0 0.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                0.0 1.0 0.0
                                1.0 1.0 0.0
                                1.0 1.0 0.0
                                1.0 1.0 0.0
                                1.0 1.0 0.0
                                0.0 1.0 1.0
                                0.0 1.0 1.0
                                0.0 1.0 1.0
                                0.0 1.0 1.0
                                0.0 0.0 1.0
                                0.0 0.0 1.0
                                0.0 0.0 1.0
                                0.0 0.0 1.0
                                1.0 0.0 1.0
                                1.0 0.0 1.0
                                1.0 0.0 1.0
                                1.0 0.0 1.0)))

Next I'll jump to the idea of nodes. We need to move the cube to where we can see it, for that we use matrices. Nodes are wrappers for matrix transforms. Entities and other nodes can go under nodes and when you render them, they do what you would expect and render their children. They are smart and only update when there is a change, so they should be fairly efficient. If we wanted we could have simply created our own matrix library and used OpenGL calls. Finally, by separating the transforms from the entities, we can reuse entities. I put the node constructor before the buffers because I need it for creating the entity. 

    (setf node (make-instance 'clinch:node))

Finally we can creat our cube entity:

    (setf cube 
	(make-instance 'clinch:entity
		       :parent node
		       :shader  shader
		       :indexes cube-indices-buffer 
		       :values `((:vertices ,cube-point-buffer)
				 (:attribute "vertexColor" ,cube-color-buffer)
				 (:normals ,cube-normal-buffer)
				 (:uniform "ambientLight" ambientLight)
				 (:uniform "lightIntensity" lightIntensity)
				 (:uniform "lightDirection" lightDirection))))
		       

Again, please remember the difference between the escaped items in the quasi-quote (escaped items use the value, while the non-escaped use the variable name). By doing this, we simply change the variables and our entity should update. Next we are ready to write the main loop:


    (defun main-loop ()
  
      (incf frame-count .01) 

      (clinch:set-identity-transform node)
      (clinch:rotate node (clinch:degrees->radians (mod frame-count 360) ) 0 0.8942871 0.44714355)
      (clinch:translate node  0 0 -1.5)
  
      (gl:clear-color 0.0 0.0 0.0 0.0)
      (gl:clear :color-buffer-bit :depth-buffer-bit)
      (clinch:render node))


I added a rotation here to show off our cube from more than one side. It should turn slowly, if it doesn't then make incf smaller. Finally we need to clean up:


    (defun clean-up ()
      (clinch:unload cube-indices-buffer)
      (clinch:unload cube-point-buffer)
      (clinch:unload cube-normal-buffer)
      (clinch:unload cube-color-buffer)  
      (clinch:unload shader))


The nodes are actual lisp objects so they don't need unloaded. Only OpenGL "objects" need unloading. And now when you run `(start)` you should see a nice spinning cube. We actually covered a lot of ground in this tutorial: phong shading, 3D shapes, nodes, animation, etc. In the [next tutorial](https://github.com/BradWBeer/CLinch/wiki/Tutorial-5) we will learn how to texture our objects with bitmap images. 
