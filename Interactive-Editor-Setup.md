This page contains a draft guide for how to get SICMUtils configured to run interactively. There are many different configurations here, so I'll be using this wiki page as I go through and get instructions set up.

Once each of these is complete, I'll migrate it over to https://cljdoc.org/d/sicmutils/sicmutils/CURRENT/doc/basics/how-to-use-sicmutils.

## Overview

SICMUtils is a Clojure library. We'll go over how to set up:

- Some folder on your machine where code will live. You might call this a "project", or a "research notebook", though the latter term is overloaded.
- A REPL, or process, into which you and your editor can feed Clojure forms. REPL stands for Real-Eval-Print-Loop. This process
  - (R)eads Clojure forms
  - (E)valuates them in a context that contains any state set up by previous forms. This can have side effects, like setting up more state or 
  - (P)prints the results, which are often Clojure forms that can be fed back into the REPL process
  - (L)oops back to the original state of waiting for input.

You can set up a REPL 

The components of an interactive setup are:

- A text editor, 

## Overall

- Get a github account
- make a project
- Follow this project, consider supporting us!

## VSCode

## Emacs, Spacemacs

## Nextjournal

Nextjournal has the full SICMUtils library loaded up by default. 

## repl.it

- make an account
- make a Clojure repl
- [ ] TODO get a template going for SICMUtils so this can be a one-press sort of thing.

NOTE: This does not seem to be set up well to run a REPL and send forms over to it.


