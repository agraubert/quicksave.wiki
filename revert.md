##### quicksave revert
usage: quicksave revert [-h] [-k FILE_KEY] [--no-stash] filename state

Reverts the specified file to the state specified by the provided state key or
alias. Quicksave will attempt to infer the file key if one is not provided
explicitly. Returns the file key iff it was inferred and the authoritative
state key reverted to

positional arguments:
  - filename:              The file to revert
  - state:                 The state key or alias to revert to.

optional arguments:
  - -h, --help:            show this help message and exit
  - -k FILE_KEY, --file-key FILE_KEY:
                        The file key which contains the state being reverted
                        to. If the file key is not specified it will be
                        inferred by the full filepath or the filename (in that
                        order). If neither the filepath nor the filename match
                        any file key aliases in this database, quicksave will
                        require the user to provide this option.
  - --no-stash:            Do not save the state under the ~stash state key
                        before reverting. This is the default if reverting to
                        ~stash, but stashing is enabled by default in all other cases. If
                        the file's full sha-256 hash is currently registered
                        as a state alias, then ~stash will simply alias this
                        file's true state key. Otherwise, the full state will
                        be saved under ~stash. The ~stash state key should not
                        be used for permanent storage as it may be frequently
                        overwritten. To save the current ~stash state
                        permanently, use '$ quicksave revert <filename>
                        ~stash' then '$ quicksave save <filename>'

Note:
- Just as with the save command, revert will attempt to infer a file key based on the absolute file path and the base filename of the target file.  See [the main page](https://github.com/agraubert/quicksave/wiki#a-note-on-key-inference) for a full description of key inference. 
- You can override the default stashing behavior by setting 'revert.stash' to 0 in the config: `$ quicksave config revert.stash 0`