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
      (glfw:do-window (:title "Tutorial 1"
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

To handle the window, OpenGL uses a Viewport. CLinch has a Viewport object so lets use it. We also need a transform for the projection matrix. (We'll create both later in the `(init)` function):

    (defvar viewport)
    (defvar projection-matrix)
    (defun window-size-callback (width height)
      (clinch::quick-set viewport 0 0 width height)
      (clinch::render viewport)
  
      (setf projection-matrix (clinch::make-perspective-transform (/ (* 65 pi) 360) (/ width height) .25 100))
     
      (gl:matrix-mode :projection)
      (gl:load-matrix projection-matrix)
      (gl:matrix-mode :modelview)
      (gl:load-identity))


    (defun window-size-callback (width height)
      (format t "Resize called with: w=~A h=~A~%" width height)
      (clinch::quick-set viewport 0 0 width height)
      (clinch::render viewport)
  
      (setf lens (clinch::make-perspective-transform (/ (* 65 pi) 360) (/ width height) .25 100))
      (setf lens-1 (sb-cga:inverse-matrix lens))
      
      (gl:matrix-mode :projection)
      (gl:load-matrix lens)
      (gl:matrix-mode :modelview)
      (gl:load-identity))
