### A Simple Refactor
The primary intended use is to provide a quick way to backup a file before making changes.
Let's say you're working on some code, `foo.py`.  `foo.py` is just some standalone file you're working on, and at the moment, it's functional.  But now, let's say you want to make some major overhaul to the code, and you want to make sure that you don't accidentally lose this functional state if the overhaul doesn't work either.

So you decide to back up the file first:
```
$ quicksave register foo.py initial

Registered new file key: foopy_FK1
Aliases for this file key: ['/abs/path/to/foo.py', 'foo.py']
Initial state key: foopy_SK1
Aliases for this state key: ['cf16aec', 'initial']
```
`foo.py` is now saved to quicksave.  You provided the alias _initial_ as an argument, because it's much easier to remember than the auto-generated key (foopy_SK1) or alias (cf16aec).

Now let's say the overhaul doesn't go quite well, and you just want to start over again.  You decide to restore the file to its original state:
```
$ quicksave revert foo.py initial

Inferred file key: foopy_FK1
State key reverted to: foopy_SK1
Old state saved to: ~stash
```
`foo.py` is now back exactly as it appeared when quicksave caputured the _initial_ state.  Additionally, quicksave has automatically saved the state of the file before you ran revert under the key _~stash_.  If you wanted take another crack at fixing your refactor, you could run

```
$ quicksave revert foo.py ~stash

Inferred file key: foopy_FK1
State key reverted to: ~stash
```
Which restores the *~stash*ed state.  When you finish the overhaul and restore `foo.py` into working order you could save the new state as well:
```
$ quicksave save foo.py refactored

Inferred file key: foopy_FK1
New state key: foopy_SK2
Aliases for this key: ['refactored', 'c7a3715']
```
Eventually, when you're done working with `foo.py` you can delete the key to save space in the quicksave database:
```
$ quicksave lookup foo.py
foo.py --> foopy_FK1

$ quicksave delete-key foopy_FK1
Deleted file key: foopy_FK1
File data saved to ~trash
```
Notice how you need to provide the canonical file key to delete-key, so you used the lookup command to find the key for the alias `foo.py` (read more on auto-generated key aliases [here](https://github.com/agraubert/quicksave/wiki#a-note-on-key-inference)).  The key is saved to `~trash` and will be overwritten the next time a key is deleted.  However, if you want to free the space immediately, you can force quicksave to clean the ~trash key:
```
$ quicksave clean -t

Cleaned 3 ~trash state keys and 6 aliases
Cleaned the ~trash file key and 0 aliases.
```