#I think a bare minumum evaluation environment is setup as follows
## install common lisp + quicklisp
## install [glfw](http://www.glfw.org/download.html), cairo and pango libraries (development packages), since these are the ffi libs needed.

## clone CLinch repo
 `git clone http://github.com/BradWBeer/CLinch.git`

## link to local projects so quicklisp can locate the system definitions
`ln -s CLinch ~/quicklisp/local-projects`

## try to run the demo
fix the path if necessary

`(progn 
  (load "./CLinch/examples/presentation01/presentation.lisp")
  (start))
`

or 

`(progn 
  (load "./CLinch/examples/simple01/test.lisp")
  (start))
`

It seems like there are few symbols exported without explicit shadowing from some of the libraries, so quicklisp will drop you into the debugger a few times due to symbol conflicts. 

## Testing on recent a linux/x64
###On SBCL, this works after restarts from the debugger to manage symbol conflicts.
###On CCL, this works after the same process.
###On clisp, `(ql:quickload :cl-glfw)` seems to open a window during installation, leave it open, and die (slime connection dies at this point).
###On CMU, I was unable to load the glfw library (on the same machine that SBCL and CCL loaded fine).

SBCL is a little chatty about optimizations, and produces a long list of notes about open coding, but in the end, the window with the presentation should appear.