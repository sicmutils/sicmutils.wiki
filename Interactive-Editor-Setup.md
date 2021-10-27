This page contains a draft guide for how to get SICMUtils configured to run interactively. There are many different configurations here, so I'll be using this wiki page as I go through and get instructions set up.

Once each of these is complete, I'll migrate it over to https://cljdoc.org/d/sicmutils/sicmutils/CURRENT/doc/basics/how-to-use-sicmutils.

THE MAIN GOAL here is to provide an entrypoint for folks to start playing with the SICM and FDG books, and whatever else I write in the system.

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

- Get the project here: https://code.visualstudio.com/

### Problems:

- [ ] Calva uses clj-kondo be default, which gives us all sorts of red underlines. We need to export a project config that gets everything set up correctly for at LEAST the main require macro from env.

## VSCode.dev

We can potentially get a project template going in the browser: https://vscode.dev/

## Emacs, Spacemacs

## Nextjournal

Nextjournal has the full SICMUtils library loaded up by default. See this perma-page for instructions: https://cljdoc.org/d/sicmutils/sicmutils/CURRENT/doc/basics/how-to-use-sicmutils

## repl.it

- make an account
- make a Clojure repl
- [ ] TODO get a template going for SICMUtils so this can be a one-press sort of thing.

NOTE: This does not seem to be set up well to run a REPL and send forms over to it.

## Klipse for Blogging

- https://blog.klipse.tech/clojure/2016/06/07/klipse-plugin-tuto.html
- This is how to include external libraries: https://github.com/viebel/klipse#clojure-only-1
- [ ] get a demo site set up on Ghost or Gitbook using embedded sicmutils

### Issues

If you add this:

```
<code class="language-klipse" data-external-libs="https://raw.githubusercontent.com/sicmutils/sicmutils/master/src/">
(ns test.sicm
   (:require [sicmutils.env :as e]))
</code>
</pre>
```

You'll see

```
Execution error.
No such namespace: taoensso.timbre, could not locate taoensso/timbre.cljs, taoensso/timbre.cljc, or JavaScript source providing "taoensso.timbre"
```

This happened when I tried to import sicmutils into maria. To get it working I had to explicitly exclude those namespaces, as here, from getting loaded, since I did NOT need them in prod: https://github.com/sritchie/maria/pull/1/files#diff-e6192e887bd6bafe16972759084f3bf6a3da1ee32b27160ac57d9f73b9f9f2bbL29

- [ ] Ask on the Klipse issues page: https://github.com/viebel/klipse/issues


