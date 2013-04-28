# My first polygon

First, copy the file from the previous tutorial. Here it is so you don't need to look for it:

    (ql:quickload :cl-glfw)
    (ql:quickload :clinch)

    (defun init ()
      )

    (defun main-loop ()
      )

    (defun clean-up ()
      )

    (defun start ()
      (declare (optimize (speed 3)))
      (glfw:do-window (:title "Tutorial 2"
                       :redbits 8
                       :greenbits 8
                       :bluebits 8
                       :alphabits 8
                       :depthbits 16
                       :opengl-version-major 3
                       :opengl-version-minor 1)
        ((init))

        (main-loop))

      ;; End Program
      (clean-up))

In order to make this window do anything interesting we have to do a little behind the scenes work. This isn't a tutorial on OpenGL, so if you don't understand what's going on I recommend finding one. Still, this might be a nice refresher if you haven't used it in a while. 

First, we need to handle window resize events. If we don't then our picture will be warped whenever we resize our window. To handle this lets add a window-size-callback function:

   (defun window-size-callback (width height)
    )

To handle the window, OpenGL uses a Viewport. CLinch has a Viewport object so lets use it. We also need a transform for the projection matrix. (We'll create the viewport object later in the `(init)` function):

    (defvar viewport)
    (defvar projection-matrix)

    (defun window-size-callback (width height)
      (clinch::quick-set viewport 0 0 width height)
      (clinch::render viewport)
      (setf projection-matrix (clinch:make-orthogonal-transform width height .25 100))
      
      (gl:matrix-mode :projection)
      (gl:load-matrix projection-matrix)
      (gl:matrix-mode :modelview)
      (gl:load-identity))

As you can see, we also added a few lines to set the viewport (quickset just keeps us from needing a four line setf) and create projection matrix. It also sets the projection matrix and resets the modelview matrix to the identity. I've used the clinch: and gl: prefixes to make it clear where each function resides. 

Next is the (init) function. First it needs to create the viewport object. Next it must register the window resize handler. And finally we can get to the business at hand, which is to draw something on the screen. Modern 3D graphics libraries use three numbers to keep the position of a single point. They also, generally, create all other shapes out of triangles. CLinch assumes you will be using triangles, as this simplifies the program and most graphics libraries do this behind the scenes anyway. So really, every 3D (or 2D even) shape  is just a collection of triangles. In order to draw a few thousand triangles it's nice to keep all the various points together in a list and have another list which tells the library which ones to use and in what order. So you end up with a list of floating value triples (one for each point) and a list of integer triples (one for each triangle). We keep lists in things called buffers which stay in the graphics card's memory. So we'll create two clinch:buffers, triangle-point-buffer and triangle-indices-buffer respectively. 

After these buffers are created, we need to tie them together into something we can draw. This is so we can use the same buffers in multiple items. We call these object clinch:entities. Entities always take a list of indexes but may or may not take other types of data. (I'll explain that in a later tutorial.) Because of this, entities take a list of other buffers and values to use later. There is a special one called "vertices" which we will use here. If you already know OpenGL, this is for use in a shader and the special names are reserved for the predefined opengl buffers. (Notice we used OpenGL version 3.1) This program uses the default shader, which just makes everything white. Here is the final `(init)` code:

    (defvar triangle)
    (defvar triangle-point-buffer)
    (defvar triangle-indices-buffer)
    
    (defun init ()
      (setf viewport (make-instance 'clinch:viewport))
      (glfw:set-window-size-callback #'window-size-callback)

        (setf triangle-point-buffer 
	    (make-instance 'clinch:buffer 
		           :Stride 3
		           :data '(   0.0  100.0 -1.0
			               -100.0 -100.0 -1.0
			                100.0 -100.0 -1.0)))

      (setf triangle-indices-buffer 
	    (make-instance 'clinch:buffer :qtype :unsigned-int
		           :target :element-array-buffer
		           :Stride 1
		           :data '(0 1 2)))

      (setf triangle 
	    (make-instance 'clinch:entity
		           :indexes triangle-indices-buffer 
		           :values `((:vertices ,triangle-point-buffer)))))

Notice the :stride, :qtype and :target arguments for the buffers. The stride is simply the number of values for each point. This is 3 for the 3D point positions and 1 for their indexes. Target is something OpenGL uses internally. Just use the default unless it is an index buffer then use :element-array-buffer. the :qtype is the OpenGL type of the buffer. It defaults to :float but we need :unsigned-int for the indexes. Finally, the data should be self explanatory. 

For the (main-loop) I've added a call to set the clear color (I like blue) and then clear the screen. It then renders the triangle entity with clinch:render. At the end of the program we need to release our buffers. Clinch uses the clinch:unload function for this. To clean things up, I've moved the viewport and projection-matrix variables to the top of the file and here is what you should have:

    (ql:quickload :cl-glfw)
    (ql:quickload :clinch)

    (defvar viewport)
    (defvar projection-matrix)

    (defvar triangle)
    (defvar triangle-point-buffer)
    (defvar triangle-indices-buffer)

    (defun init ()
      (setf viewport (make-instance 'clinch:viewport))
      (glfw:set-window-size-callback #'window-size-callback)
    
      (setf triangle-point-buffer 
        (make-instance 'clinch:buffer 
	               :Stride 3
		       :data '(   0.0  100.0 -1.0
	    		       -100.0 -100.0 -1.0
	    		        100.0 -100.0 -1.0)))
    
      (setf triangle-indices-buffer 
    	(make-instance 'clinch:buffer :qtype :unsigned-int
    		       :target :element-array-buffer
    		       :Stride 1
    		       :data '(0 1 2)))
    
      (setf triangle 
    	(make-instance 'clinch:entity
    		       :indexes triangle-indices-buffer 
    		       :values `((:vertices ,triangle-point-buffer)))))
     
    (defun main-loop ()
      (gl:clear-color 0.0 0.0 1.0 0.0)
      (gl:clear :color-buffer-bit :depth-buffer-bit)
      (clinch:render triangle))
    
    (defun clean-up ()
      (clinch:unload triangle-point-buffer)
      (clinch:unload triangle-indices-buffer))

    (defun window-size-callback (width height)
      (clinch::quick-set viewport 0 0 width height)
      (clinch::render viewport)
  
      (setf projection-matrix (clinch:make-orthogonal-transform width height .25 100))

      (gl:matrix-mode :projection)
      (gl:load-matrix projection-matrix)
      (gl:matrix-mode :modelview)
      (gl:load-identity))

    (defun start ()
      (declare (optimize (speed 3)))
      (glfw:do-window (:title "Tutorial 2"
                       :redbits 8
                       :greenbits 8
                       :bluebits 8
                       :alphabits 8
                       :depthbits 16
                       :opengl-version-major 3
                       :opengl-version-minor 1)
        ((init))

        (main-loop))

      ;; End Program
      (clean-up))

Again, type `(start)` in the REPL. This time, however, you should see a white triangle on a blue background. It seems like a lot, but what we've done usually takes pages of code in other languages and libraries. Currently, there is no color. For that we must use something called a shader which will learn about [in the next tutorial](tutorial 3).