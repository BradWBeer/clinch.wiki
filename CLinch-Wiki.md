# Welcome

Let's face it. Writing graphics software is hard. 

* It's hard because it's a complex subject requiring a polyglot who understands linear algebra, general programming, GUI programming, shader programming and 3D fundamentals _in addition to_ knowing the problem domain.
* It's hard because it's a very complex subject with many different uses across a multitude of platforms. 
* It's hard because it requires a complete application to tell if anything is working. 
* It's hard because the underlying graphics libraries are large, and very general. 

CLinch can't change the nature of graphics programming, but it can try to make your most common tasks simple.
It should also provide a way to work around or outside of CLinch's design without difficulty. 
To do this, it is written as a transparent interface to the graphics engine where the developer can easily discover where to insert new library calls without feeling they are violating the spirit of CLinch or leaving it in an unspecified state. 

CLinch is a set of "blocks" you can (but not must) use to make your lisp software simple and robust. It was created to serve as a "lispy" library with which to create lispy applications. It doesn't use a particular windowing library (it must be supplied separately) nor should it be specific to any Common Lisp implementation. Hopefully, the design is general enough to be ported easily to other platforms beside OpenGL. 

So please, dive right in with one of the examples. Or start making your application immediately with a template. Or even better, contribute to the codebase to make CLinch more stable and capable. 

