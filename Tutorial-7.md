## The Writing on the Wall ##

Text is tricky. Not only is it tricky, it is common enough to make it seem like text is just a natural extension to any 2D library. Without tying to dissuade anyone, text involves problems such as kerning, spacing, fonts, languages, layout direction, alignment, points, and much, much more. Early computers simply used predefined blocks to create monospaced text. This works well, and is often desirable but good looking text is difficult. Good looking text in any language is almost impossible. This is why I included the Pango library in CLinch. 

Pango simplifies text by using layouts, which are comparable to paragraphs. It's still a complex object to work with, so Pango created its own markup to help simplify things. CLinch allows easy access to this markup functionality through lispy-styled markup. Pango also includes a sister library which allows Cairo to be the renderer and perform Cairo operations, such as fill and stroke, on the text. This is a potent combination which allows for almost any conceivable text in out textures. This also means CLinch handles the details for converting between OpenGL, Cairo, Pango and XML. The result makes drawing text a treat rather than a chore.

We will again modify our previous tutorial. This time we need to add a few libraries to the top of the file. 

```lisp
(ql:quickload :clinch-pango)
(ql:quickload :alexandria)
```

CLinch-Pango is the sub-library which imports Pango, Pango-Cairo, and some useful CLinch utilities. Next, we don't need to pass draw function anything this time, so we'll simplify that. Also, in order to better read our text, we will will make the cube rotate on just the Y axis.

```lisp
(when (zerop (mod frame-count 200))
    (draw-on-texture))
    

  (incf frame-count 1) 

  (clinch:set-identity-transform node)
  (clinch:rotate node (clinch:degrees->radians (mod frame-count 360) ) 0 1 0)
```

