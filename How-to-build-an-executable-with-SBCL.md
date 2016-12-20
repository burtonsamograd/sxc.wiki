In the sxc Makefile, you'll find the following line

```make
sxc: sxc.lisp
	sbcl --no-userinit --load sxc.lisp --eval "(sb-ext:save-lisp-and-die \"sxc\" :toplevel 'main :executable t)"
```

This command creates the stand alone ./sxc executable.  This is a property of most Common Lisp implementations known as "writing an image", or dumping the complete program to an executable.

I purposely keep the sources of sxc in a single .lisp file to keep building simple.

If we go from left to right in the options, we'll see the following commands:

- --no-user-init

    don't load ~/.sbclrc

- --load sxc.lisp

    load the file sxc.lisp

- --eval (sb-ext:save-lisp-and-die "sxc" :top-level 'main :executable t)

    save the core image to the file "./sxc", calling the top level function main (instead of a repl) and make the file executable by prepending the executable image to it.

This depends on a function 'main' defined in your lisp source file.

A generalization of this would be for the make file to compile main.lisp:

```make
a.out: main.lisp
	sbcl --no-userinit --load main.lisp --eval "(sb-ext:save-lisp-and-die \"a.out\" :toplevel 'main:main :executable t)"
```

And then the contents of main.lisp would be:

```cl
(defpackage :main
   (:use cl))
(in-package :main)

(defun main ()
    (format t "Hello, World!"))
```

That is how to build an executable image with SBCL.

Discussion: https://www.reddit.com/r/lisp/comments/5jbsle/how_to_build_an_executable_with_sbcl/