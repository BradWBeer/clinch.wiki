## Pictures Within Pictures

We started in 2 dimensions and have moved to 3 dimensions. Now we are going to move back to 2 dimensions again. This time, however, we will be putting 2D images on our 3D entities. In this tutorial, we take the box from the last tutorial and wrap it with an image. 

First, some theory. We know about shaders. We know we need to write one. So what exactly do we need to our shader? We know we will need send the vertices and , if we want lighting, the normals. But if we want to wrap our shape in a texture we also need to pass the texture and where on the texture the vertices should go. The texture to vertex map is called the texture coordinate buffer, and it's a buffer with 2 values per vertex: the texture's 2D coodinates. We already know how to send this to our shader. 

The image itself is a different story. What is a "texture"? In CLinch a texture is a subtype of buffer. Remember that buffers a bits of the graphics card's memory which we can access. So it's really just a collection of bits with some extra information to tell the graphics library how to display it. CLinch uses the clinch:texture object, which is a subclass of clinch:buffer. It handles the creation, usage and destruction of textures and their buffers. So we don't really care about file format. We simply tell CLinch what to do and it loads it. 

So how do we get our texture to the shader? With a thing called a sampler. A sampler is an opaque handle, so we don't end up caring what the sampler is, except that the identifier is an int. All we need to do is make a uniform (since it is the same across the entire shader run) and tell CLinch to use the specific texture in the entity like any other value. Once the sampler and other data is in our shader, the rest is easy. Well, straightforward anyway. To simplify this tutorial, we will start with tutorial04 and change a few things. First we will modify the global variables and the shaders:

    ;; shader
    (defvar shader)
    
    ;; cube entity
    (defvar cube)
    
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
    (defvar lightDirection '(0.5772705 0.5772705 0.5772705))

    ;; texture01 is the texture
    (defvar texture01)

    ;; textureCoord is the texture coordinate value of the vertex
    (defvar cube-texture-coordinate-buffer)

    ;; fragmentColor takes the vertexColors, mixes them by distance and sends them to the fragment shader
    (defvar vertex-shader-source
      "
    #version 120

    uniform   sampler2D texture01;
    
    uniform   vec3      ambientLight;
    uniform   vec3      lightDirection;
    uniform   vec3      lightIntensity;
    
    attribute vec2      textureCoord;
    
    varying   vec3      vLightIntensity;
    varying   vec3      vAmbientLight;
    varying   vec2      vTextureCoord;
    
 
    void main() {
                gl_Position = ftransform();

                vLightIntensity = max(dot(lightDirection,
                                           normalize(gl_NormalMatrix * gl_Normal)),
                                      0) * lightIntensity;

                vAmbientLight = ambientLight;
                vTextureCoord = textureCoord;
    }")


    (defvar fragment-shader-source
      "
    #version 120

    uniform   sampler2D texture01;
    varying   vec3      vLightIntensity;
    varying   vec3      vAmbientLight;
    varying   vec2      vTextureCoord;
    
    
    void main() {
                 gl_FragColor = texture2D(texture01, vTextureCoord) * vec4(vAmbientLight + vLightIntensity, 1);
            }")

There are a few things I would like to point out. First, since I calculate the fragment color in the fragment (meaning it's not being interpolated from vertex values) I must calculate the vertex's light intensity and pass that to the fragment shader (which *is* interpolated). Then each fragment can be lit using the color at that point in the texture. Second, the texture uniform, texture01, is of type sampler2D. This isn't an integer although that's what we pass to the shader.

Now we can change our clinch:shader's constructor:

     (setf shader (make-instance 'clinch:shader
                                 :name "shader"
                                 :vertex-shader-text vertex-shader-source
                                 :fragment-shader-text fragment-shader-source
                                 :attributes '(("textureCoord" :float))
                                 :uniforms   '(("texture01" :int)
                                 ("ambientLight" :float)
                                 ("lightIntensity" :float)
                                 ("lightDirection" :float))))

Again, note that the texture is just an integer. Really, I can't think of much more to say here, the constructor comes directly from the shader's source. Anyway, we don't need a color buffer anymore so let's modify it to become our texture coordinate buffer:

    (setf cube-texture-coordinate-buffer 
        (make-instance 'clinch:buffer 
                       :Stride 2
                       :data '(0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0
                       0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0
                       0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0
                       0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0
                       0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0
                       0.0 1.0
                       1.0 1.0
                       0.0 0.0
                       1.0 0.0)))

Nothing surprising here. Since our texture is 2 dimensional, our buffer has a stride of 2. Now we get to loading our texture. CLinch supports the freeimage library, which can read most image file formats. But freeimage isn't normally installed on most computers so I'm just using cl-cairo and clinch-cairo. We'll need to add `(ql:quickload :clinch-cairo)` to our list of libraries to load. Then we can use clinch:create-texture-from-png to load the image and create a texture for it:

    (setf texture01
        (clinch::create-texture-from-png (concatenate 'string 
                                            (directory-namestring
                                            (asdf:system-relative-pathname :clinch "clinch.asd"))
                                            "examples/Tutorial05/lambda.png")))

Nevermind the concatenation, it's just so we can find the proper directory wherever your CLinch library is installed. All it needs is a string with the pathname. Finally, we need to modify our cube's entity constructor slightly:

    (setf cube 
        (make-instance 'clinch:entity
                       :parent node
                       :shader  shader
                       :indexes cube-indices-buffer 
                       :values `((:vertices ,cube-point-buffer)
                        (:attribute "textureCoord" ,cube-texture-coordinate-buffer)
                        (:normals ,cube-normal-buffer)
                        (:uniform "texture01" ,texture01)
                        (:uniform "ambientLight" ambientLight)
                        (:uniform "lightIntensity" lightIntensity)
                        (:uniform "lightDirection" lightDirection))))

And that's it! All that's left is calling `(start)` to show off our efforts. In our [next tutorial](https://github.com/BradWBeer/CLinch/wiki/Tutorial-6) we will learn how to modify a texture once we've created it.