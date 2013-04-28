# Shaders

If you don't know what shaders are, then you may want to learn about them before proceeding. In review, shaders are little programs which modify vertexes and fragments (pixels). Your program feeds data to the vertex shader and the vertex shader feeds data to the fragment shader. Finally, the fragment shader feeds its data to a texture (usually the screen). Data is sent though uniforms and attributes. Uniforms hold static data which are the same across every vertex and fragment for the entire run. Attributes are lists of items, such as the color or texture coordinate of each vertex. "Varying" values are passed from the vertex shader to the fragment shader. OpenGL has a list of special variables for holding things like the projection matrix and current vertex, if you choose to use them. We will use a few of these in this tutorial in order to simplify the example. 

OpenGL uses a C-like language to create shaders. It takes strings which hold the shader programs and send them to OpenGL to be compiled and linked. The clinch:shader object handles the housekeeping for you, including compiling and linking the shaders, keeping track of uniforms and attributes and setting the correct values and active shader. 

In this tutorial, we will create a shader program (made of a vertex and fragment shader) with an attribute and a uniform. We will take the triangle from the previous example and add color to each vertex using a buffer (list of color values). We will also set a shader-wide value (uniform) for the transparency. The result will be a triangle which will interpolate the color from each point of the triangle across the entire triangle and will change from fully transparent to fully opaque. This may not be the best way to accomplish this, but it's a simple example which demonstrates uniforms and attributes. 

# Shader Source

First we will need a variable for the shader object, alpha value, vertex shader source and fragment shader source:
    
    (defvar shader)
    (defvar alpha)

    ;; alpha is the amount of alpha to use
    ;; vertexColor is the color value of the vertex
    ;; fragmentColor takes the vertexColors, mixes them by distance and sends them to the fragment shader
    (defvar vertex-shader-source
          "
    #version 120

    uniform  float alpha;
    attribute vec3 vertexColor;
    varying   vec4 fragmentColor;

    void main() {
                gl_Position = ftransform();
                fragmentColor = vec4(vertexColor, alpha);
            }")
    
    (defvar fragment-shader-source
          "
    #version 120
    varying vec4 fragmentColor;
    void main() {
                gl_FragColor = fragmentColor;
            }")

I could have used a file to hold the shader sources but I chose simple strings for clarity. Next, under the other triangle variables, we add `(defvar triangle-color-buffer)` for the color buffer. This will hold a list of colors for each vertex. Now we need to add to our (init) function.


    (defun init ()

      (setf alpha .5)

      (setf viewport (make-instance 'clinch:viewport))
      (glfw:set-window-size-callback #'window-size-callback)

      (gl:enable :blend :depth-test :line-smooth :point-smooth :polygon-smooth :texture-2d)
      (%gl:blend-func :src-alpha :one-minus-src-alpha)


      (setf shader (make-instance 'clinch:shader
                                  :vertex-shader-text vertex-shader-source
                                  :fragment-shader-text fragment-shader-source
                                  :attributes '(("vertexColor" :float))
                                  :uniforms   '(("alpha" :float))))


      (setf triangle-point-buffer 
            (make-instance 'clinch:buffer 
                           :Stride 3
                           :data '(   0.0  100.0 -1.0
                                   -100.0 -100.0 -1.0
                                    100.0 -100.0 -1.0)))

      (setf triangle-indices-buffer 
            (make-instance 'clinch:buffer 
                           :qtype :unsigned-int
                           :target :element-array-buffer
                           :Stride 1
                           :data '(0 1 2)))

      (setf triangle-color-buffer 
	    (make-instance 'clinch:buffer 
                           :Stride 3
                           :data '(1.0 0.0 0.0 
                                   0.0 1.0 0.0 
                                   0.0 0.0 1.0)))

      (setf triangle 
            (make-instance 'clinch:entity
                           :shader  shader
                           :indexes triangle-indices-buffer 
                           :values `((:vertices ,triangle-point-buffer)
                                     (:attribute "vertexColor" ,triangle-color-buffer)
                                     (:uniform "alpha" alpha)))))

You will notice we set alpha to .5. This sets transparency to half to start. Then we have a new gl:enable function. This sets up OpenGL properly for using alpha. Notice that we can simply call into OpenGL when we need to. The blend-func tells OpenGL how to mix the colors. 

Next we create a clinch:shader object. This object take the shader sources and a list of the attributes and uniforms and each item's type. Notice that this is the base type, not how long it is. So vec3 become a float while alpha remains a float. Creating the shader object compiles and links the sources and also maps the attribute and uniform "names". 

The next change is the addition of the triangle-color-buffer. There is nothing new here, we just use this buffer for something different, namely holding color data instead of position data. After that, only the clinch:entity creation has changed. Here we have added the shader under :shader. Under the :values, however, we've added a new attribute, named "vertexColor", which uses the triangle-color-buffer. Notice this is the same name as we used under our vertex shader for the color data. Under that we've added a uniform named "alpha" which gets it's data from the variable alpha. 

Notice we create the list by using quasi-quotes. Also notice the commas before the buffer names but not before "alpha". The difference here is we are using the _values_ for the first two and the _variable name_ for the last. This is a little tricky, but if we didn't do this, then we would need to change the value inside the clinch:entity instead of simply changing the variable. 

After that, we are almost done with our changes. (main-loop) needs to update alpha, so we add `(setf alpha (mod (+ alpha 1/60) 1.1))`. One of the corners are blue so we change the clear color to black. Finally we need to clean up so we add ` (clinch:unload shader)` to (clean-up). Now evaluate and run `(start)` from the REPL. Now we see a pretty red, green and blue triangle which pulses from fully transparent to completely opaque. Try changing the background color to show that it actually _is_ transparent. 

[In our next tutorial](Tutorial 4), we'll learn to use the clinch:texture object to add textures to our scene.