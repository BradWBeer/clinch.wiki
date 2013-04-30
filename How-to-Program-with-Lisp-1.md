## What Do You Want?

The problem with most programming tutorials is they teach the mechanism for creating programs specific programs but don't mention how to take an idea an encode it into something new. This makes sense since you need to know the language in order to write in it. Once you have a feel for the language, however, I see most tutorials tack towards more difficult algorithms. This is good and can help your advanced programming skills, but it neglects something important:

**It doesn't show you how to solve problems with your new skills.**

While all Turing complete languages are equivalent, there is a reason we have more than one. Different languages are made for solving different types of problems. Perl, for example, is useful for text processing and command line scripting. That's the theory anyway. Some don't really have much of a purpose. XSLT comes to mind. Then there are some which are good for general programming, like C. Then there is Lisp. I'm tempted to say that Lisp is good for most types of programming, and it is. Like the kid who gets picked first in gym class, it can do many things better than the specialized players, but he also has his specialty. Lisp can do many things well, but where it really shines is problem solving.

Some languages are good for expressing complex ideas simply. Others are interactive. Still others are easily extendable. Lisp has all these traits and moreover, they work together to create a much greater gestalt. This makes it simply extendable while interacting with it. In this tutorial, I'm going to start with a problem work out the solution using lisp. This is not a toy tutorial, I expect to create a useful tool. Along the way you will learn how I reason out my solution from a need. So, what do I want to make?

In my work, I use regular expressions constantly. I find them fascinating. However, Quicklisp already has a Perl compatible regular expression parser. It's a great library... for text. It also doesn't allow me to specify if I need Deterministic or Non-Deterministic Finite Automata (DFA or NFA). The difference is subtle, but important. So what I want is **a super-regular expression parser**.

## DFA and NFA

Both DFAs and NFAs are state machines. The get events and they change states. The deterministic part means they can be in only a single state at any time. So a DFA is a single state and NFAs has list of states. When we parse something, a DFA is simpler as it is only one set of items to look at, ever. NFAs are a little more complex as either you need to send each event to every active state or save your events in case the first one doesn't work out. Oh, look there, we even have a choice in NFAs! It looks like we will have DFAs, sequential NFAs and parallel NFAs. The cool part is these are all just state machines. Once we create them, they all work the same. This suggests we can use the same data structure for a three. 

So we need to create state machines and hold them in memory. Let's start with some definitions: What *is* a state? Well, a state should have a list of events to match, instructions to perform when they do match and a list of states which should then be active. I assume there should also be a default path. This is a good start. It may not be completely correct, but we can try it out and see where it goes. Now we are ready for the first rule of Lisp problem solving:

**Define some data and put it into a tree**

So fire up your REPL and let's try just listing out what we stated above:

    '(DATA
	   (EVENT EVENT-HANDLER NEXT-STATE NEXT-STATE)
	   (EVENT EVENT-HANDLER NEXT-STATE NEXT-STATE)
           ...
	   (DEFAULT EVENT-HANDLER NEXT-STATE NEXT-STATE))

This demonstrates a few things. One, all data can be held in a tree. Second, feel free to "doodle" with your data. I added room for some data to the front of my STATE. It also occurs to me that the default handler may point back to the start of the state. Since a CONS cell is just a couple of pointers, this is easy to do. However if we attempted to print that we would be in an infinite loop. To fix this we can tell Lisp to watch out for circular references. Type this in your REPL:

    (setf *print-circle* t)

Now we need to build a few utilities. We need to make a state, get/set the data, and get/set the events. We could also use some utilities for the events themselves.

    (defmacro make-event (event handler &rest state-changes)
      `'(event handler ,@state-changes))

    (defmacro event-event (event)
      `(first ,event))

    (defmacro event-handler (event)
      `(second ,event)
	
    (defmacro event-state-chages (event)
      `(cddr ,event))

    (defmacro make-state (data &rest events)
      `'(,data
         ,@events))

    (defmacro state-data (state)
      `(first ,state))

    (defmacro state-events (state)
      `(cdr ,state))

Why did I choose macro instead of functions? So I didn't need to write both a setter and a getter? Why even bother writing such simple macros in the first place? Because I've already screwed up, I just don't know where yet. When I need to change my data's structure, I can change it all in these macros and it *should* just work. 

What you can't see here is the process I went through to make these macros. First I just sketched out the data, for example make-event:

    '(event
      event-handler
      state-1
      state-2)

    (EVENT EVENT-HANDLER STATE-1 STATE-2)

And I use the '*', '**', and '***' (and sometimes '+', '++', '+++') variables to play with the data.

    (caar *)

    The value EVENT is not of type LIST.
       [Condition of type TYPE-ERROR]

    (cddr *)

    (STATE-1 STATE-2)

Then I wrapped what worked in a macro. Notice I confused caar with cddr. By testing our simple little commands from the REPL at the start we can save ourselves untold misery in the future. I mean, it's already been unit tested!

Now we need to make a simple state machine and some functions to fire events. The first time we do anything we should do it manually to test our assumptions so:



    ;; This takes a single state and object (like a character) and returns a list
    (defun do-event (state event &key (test #'eql))
      (let ((search (or (assoc event (state-events state) :test test)
                        (assoc :DEFAULT (state-events state) :test #'eq))))
              (if search 
                  (destructuring-bind (event handler states) search
                     (funcall handler event states)
	             states)
                  (list state))))
	
    ;; Takes a list of states and applies do-event to each and collects the results into single list...
    (defun fire-event (states event &key (test #'eql))
      (remove-duplicates
        (loop for i in states
              append (do-event i event :test test))))

    (setf _L (make-state #\L))
    (setf _I (make-state #\I))
    (setf _S (make-state #\S))
    (setf _P (make-state #\P))
    (setf _END (make-state 'END))
    
    (setf default-event (make-event :DEFAULT
                                    (lambda (&rest args)
                                        (print "NO MATCH!"))
                                    _L))

    (add-event _L default-event)
    (add-event _L (make-event #\L
                              (lambda (&rest args)
                                    (print "FOUND L!"))
                              _I))


    (add-event _I default-event)
    (add-event _I (make-event #\I
                              (lambda (&rest args)
                                    (print "FOUND I!"))
                              _S))

    (add-event _S default-event)
    (add-event _S (make-event #\S
                              (lambda (&rest args)
                                    (print "FOUND S!"))
                              _P))

    (add-event _P default-event)
    (add-event _P (make-event #\P
                              (lambda (&rest args)
                                    (print "FOUND P!"))
                              _END))

    (add-event _END (make-event :DEFAULT
                                (lambda (&rest args)
                                    (print "MATCHED LISP!"))
                                _END))

Now I create a list of states and can start testing:

    (setf state (list _L))

    (#1=(#\L
         (#\L #
          (#\I
           (#\I #
            (#\S
             (#\S # (#\P (#\P # #2=('END (:DEFAULT # #2#))) #3=(:DEFAULT # #1#)))
             #3#))
           #3#))
         #3#))

    (setf state (fire-event state #\L))
    "FOUND L!" 
    (#1=((#\I
          (#\I #
           (#\S
            (#\S #
             (#\P (#\P # #2=('END (:DEFAULT # #2#)))
              #3=(:DEFAULT # (#\L (#\L # . #1#) #3#))))
            #3#))
          #3#)))

Removing the hideous (but correct) return values we get:

    (setf state (fire-event state #\I))
    "FOUND I!" 
    (setf state (fire-event state #\S))
    "FOUND S!" 
    (setf state (fire-event state #\P))
    "FOUND P!" 
    (setf state (fire-event state #\W))
    "MATCHED LISP!" 

Testing this way was important, as it uncovered an subtle error. 

    (defmacro make-event (event handler &rest state-changes)
      `(list ,event ,handler ,@state-changes))

    (defmacro make-state (data &rest events)
      `(list ,data
             ,@events))

These changes force the spliced (@'ed) values to evaluate. Otherwise I would only get the name. Notice how even trivially correct code can be subtly flawed. This is why the interactive approach is so powerful; I didn't need to wait until I was done with a sprint to know something was wrong.

Also, you might have noticed that add-event, do-event and fire-event all operate on state and event data. This is a common idea because if our data did not interact, they would likely be in different programs. This is a good "code smell" I like to point out when I see it. If you have two sets of objects that don't mingle, they should be at different parties.

We also learned a little about our domain problem. Notice it was easiest to make all the states first. Then add the default handler and then add all the normal state changes. This will likely remain our approach. It *is* a pain to type this out every time, so let's sketch out how we would rather define our state machine:

    (let ((default-event )'(:DEFAULT
                           (lambda (&rest args)
                           (print "NO MATCH!"))
                           _L))
      (make-state-machine
         (_L  'L
              (#\L (lambda (&rest args) (print "FOUND L!")) _I)
              default-event)

         (_I  'I
              (#\L (lambda (&rest args) (print "FOUND I!")) _S)
              default-event)

         (_S  'S
              (#\L (lambda (&rest args) (print "FOUND S!")) _P)
              default-event)

         (_P  'P
              (#\L (lambda (&rest args) (print "FOUND P!")) END)
              default-event)

         (END 'END
              (:DEFAULT (lambda (&rest args) (print "MATCHED LISP!")) END)
              default-event)))

This will be a complex macro, but it is make simple if we start with a function which takes the data from make-state-machine and outputs another list:

    (defun make-state-machine (body)
       (loop for i in body collect i)) 

Then we can modify each item in the list:

    (make-state-machine 
          '((_L  'L
	         (#\L (lambda (&rest args) (print "FOUND L!")) _I)
                  default-event)
	       ...

    ((_L 'L (#\L (LAMBDA (&REST ARGS) (PRINT "FOUND L!")) _I) DEFAULT-EVENT)
      ...

Then we can begin hammering our list into the proper form:

    (defun make-state-machine (body)
       `(let 
          ,(loop for (name data . events) in body
                 collect (list name `(make-state ,data)))))

    (LET ((_L (MAKE-STATE 'L))
          (_I (MAKE-STATE 'I))
          (_S (MAKE-STATE 'S))
          (_P (MAKE-STATE 'P))
          (END (MAKE-STATE 'END)))
      )

That looks good. Now we can add the events...

    (defun make-state-machine (&rest body)
        `(let 
	   ,(loop for (name data . events) in body
	          collect (list name `(make-state ,data)))
           ,@(loop for (name data . events) in body
	           append (loop for e in events
		                collect `(add-event ,name (make-event ,@e))))))
	 
    (LET ((_L (MAKE-STATE 'L))
          (_I (MAKE-STATE 'I))
          (_S (MAKE-STATE 'S))
          (_P (MAKE-STATE 'P))
          (END (MAKE-STATE 'END)))
      (ADD-EVENT _L (MAKE-EVENT #\L (LAMBDA (&REST ARGS) (PRINT "FOUND L!")) _I))
      (ADD-EVENT _L
                 (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                             _L))
      (ADD-EVENT _I (MAKE-EVENT #\I (LAMBDA (&REST ARGS) (PRINT "FOUND I!")) _S))
      (ADD-EVENT _I
                 (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                             _L))
      (ADD-EVENT _S (MAKE-EVENT #\S (LAMBDA (&REST ARGS) (PRINT "FOUND S!")) _P))
      (ADD-EVENT _S
                 (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                             _L))
      (ADD-EVENT _P (MAKE-EVENT #\P (LAMBDA (&REST ARGS) (PRINT "FOUND P!")) END))
      (ADD-EVENT _P
                 (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                             _L))
      (ADD-EVENT END
                 (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "MATCHED LISP!"))
                             END)))

This looks good. There is only one small issue, it doesn't work when I run it. It turns out that since I'm only modifying the variable in add-event. This means any forward definitions are a list with just the data. I fixed this by changing add-event:

    (defmacro add-event (state event)
      `(nconc ,state (list ,event)))

Funny how something so simple can be so difficult. Again, it's a good thing we are testing as we go along. Oh, and one other thing. In order to get the data we need from the (let ... statement, I need to return something. Let's add a start-state and return it in a list. If it's already a list then just return it. Also, let's make this a full fledged macro:

    (defmacro make-state-machine (start-state &rest body)
      `(let 
           ,(loop for (name data . events) in body
                  collect (list name `(make-state ,data)))
          ,@(loop for (name data . events) in body
	          append (loop for e in events
		               collect `(add-event ,name (make-event ,@e))))
          ,(if (atom start-state)
	       `(list ,start-state)
	       `(list ,@start-state))))

    (macroexpand '(make-state-machine 
		     _L
            (_L  'L
                         (#\L (lambda (&rest args) (print "FOUND L!")) _I)
                         (:DEFAULT (lambda (&rest args) (print "NO MATCH!")) _L))
		    (_I  'I
                         (#\I (lambda (&rest args) (print "FOUND I!")) _S)
                         (:DEFAULT (lambda (&rest args) (print "NO MATCH!")) _L))
		    (_S  'S
                         (#\S (lambda (&rest args) (print "FOUND S!")) _P)
                         (:DEFAULT (lambda (&rest args) (print "NO MATCH!")) _L))
		    (_P  'P
                         (#\P (lambda (&rest args) (print "FOUND P!")) END)


      (LET ((_L (MAKE-STATE 'L))
            (_I (MAKE-STATE 'I))
            (_S (MAKE-STATE 'S))
            (_P (MAKE-STATE 'P))
            (END (MAKE-STATE 'END)))
        (ADD-EVENT _L (MAKE-EVENT #\L (LAMBDA (&REST ARGS) (PRINT "FOUND L!")) _I))
        (ADD-EVENT _L
                   (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                               _L))
        (ADD-EVENT _I (MAKE-EVENT #\I (LAMBDA (&REST ARGS) (PRINT "FOUND I!")) _S))
        (ADD-EVENT _I
                   (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                               _L))
        (ADD-EVENT _S (MAKE-EVENT #\S (LAMBDA (&REST ARGS) (PRINT "FOUND S!")) _P))
        (ADD-EVENT _S
                   (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                               _L))
        (ADD-EVENT _P (MAKE-EVENT #\P (LAMBDA (&REST ARGS) (PRINT "FOUND P!")) END))
        (ADD-EVENT _P
                   (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "NO MATCH!"))
                               _L))
        (ADD-EVENT END
                   (MAKE-EVENT :DEFAULT (LAMBDA (&REST ARGS) (PRINT "MATCHED LISP!"))
                               END))
        (LIST _L))
                               (:DEFAULT (lambda (&rest args) (print "NO MATCH!")) _L))
      		    (END 'END
      		         (:DEFAULT (lambda (&rest args) (print "MATCHED LISP!")) END))))
      
So this works nicely. Now we can create arbitrary state machines and even take them apart and inspect them. In the next installment, we will learn a little more about NFAs, DFAs and transforming between them. We might also get to the he star, concatenation and union operators.