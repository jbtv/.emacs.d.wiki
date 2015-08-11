This is just copy/pasted from a slack conversation between Blake & Julian, helpful tips for using emacs on Mac OSX. A few bits of it are specific to ropes (just the nrepl port numbers, I think).


`,cj   cider-jump`

`,wd   window-delete`

`,,x   run-emacs-command` (edited)

`cider-connect   <-- the emacs command to connect to a repl`

7888 <--- the client-side nrepl port

7887 <---- server side

`,pa   <-- ag search across project`

`,bl    <-- list emacs buffers`

`Ctrl+6   <--- go back to last buffer (e.g. after cider-jump)`

`/     <-- search within file`

`n     <--- in command mode, jump to next search match`

`u    <--- in command mode, undo`

`Ctrl+r   <--- in command mode, redo`

Ace-jump-mode:

```SPACE to activate, then type the two characters you are trying to jump to, then press whatever red 
character emacs puts there```

copy/paste:   `Shift+v to select lines, or v to select a region`

`y to yank (copy)`

`p to paste`

getting the cljs repl running in emacs:

start figwheel in a terminal

open emacs

`:e (from command mode) and type project.clj (any clojure file in the project will do)`

once you have a clojure file open, run the emacs command `cider-connect` and give port 7888

`,bl` to list buffers and choose the nrepl buffer OR `,cr` (for cider-repl) will jump straight to the nrepl 
buffer

in the nrepl buffer, at the `user=>` promt, enter:



`user> (use 'figwheel-sidecar.repl-api) (cljs-repl)`

to jump to a file: `,,/` (this is based on command-t)

jump to dir: `,,.`
