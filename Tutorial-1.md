# Introduction

The CLinch graphics engine is meant to be a simpler alternative for 2 and 3 dimensional graphics development in Lisp. It is meant to only be a graphics engine so it doesn't contain any windowing libraries or game asset importers, etc. This is by design, in order to make CLinch more useful to a wide array of developers. It currently requires OpenGL (through CL-OpenGL). It also includes binders for the Cairo Vector Graphics Library, Pango Test Layout Engine, and FreeImage File Format Read/Write Library. 

For these tutorials, you will need a implementation of Common Lisp. I recommend SBCL, as that is what I use. [You can find it here.](http://www.sbcl.org/platform-table.html) I will also be using QuickLisp, a wonderful package management tool. [Follow these instructions](http://www.quicklisp.org/beta/#installation), if you don't already have it. Next you will need CL-OpenGL and CL-GLFW. To install these, start up an REPL and use quicklisp:quickload to install them as follows:

    (quicklisp:quickload :cl-opengl)
    (quicklisp:quickload :cl-glfw)

Finally, go to your "~/quicklisp/local-projects/" directory (this will be different in windows) and type:

`git clone http://github.com/BradWBeer/CLinch.git`

This should create a directory named "CLinch". Quicklisp looks in "local-projects" automatically, so this will let you 'quickload' CLinch the same as the other packages. If you don't have git, you can find it [here](http://git-scm.com/). In you slime session load CLinch with the following to verify everything works:

`(quicklisp:quickload :clinch)`

Congratulations, you're system should be setup properly for CLinch.

# Creating a Window

In order to creating a window, we need to load up our windowing library CL-GLFW and CLinch. So open up a new file (I named my "tutorial01.lisp") and add the following lines:

    (ql:quickload :cl-glfw)
    (ql:quickload :clinch)

Now we need some placeholder functions for initialization, clean-up and the main loop:

    (defun init ()
      )

    (defun main-loop ()
      )

    (defun clean-up ()
      )

Finally, we can add the start function. This will create the window and call the various functions we defined. It doesn't seem like it does much, but creating an OpenGL window is a tedious task and this can almost be done from memory. 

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

Save, load the file and run `(start)`. You should see a black window with the title "Tutorial 1". Hopefully it was fairly easy. In the [next tutorial](Tutorial 2) we will make some simple shapes!