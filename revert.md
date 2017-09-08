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
  - --stash:            Save the current state of the file to ~stash. This is
                        the default except when reverting to ~stash.
  - --no-stash:         Opposite of --stash. This is the default when
                        reverting to ~stash

Note:
- Just as with the save command, revert will attempt to infer a file key based on the absolute file path and the base filename of the target file.  See [the main page](https://github.com/agraubert/quicksave/wiki#a-note-on-key-inference) for a full description of key inference. 
- If neither `--[no-]stash` option is provided, quicksave will fallback on its default behavior to always use the ~stash unless reverting to ~stash.  You can change the default behavior by setting the configuration key `revert.stash` to `0` or `1` which will disable or enable stashing, respectively.