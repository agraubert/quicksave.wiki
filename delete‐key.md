##### quicksave delete-key
usage: quicksave delete-key [-h] [--no-save] [-c] [filekey] target

Deletes a file or state key, and all its aliases

positional arguments:
  - filekey:              If provided, delete the state key <target> from within
                       this file key (or alias)
  - target:               The target file or state key to delete. Iff <filekey>
                       is provided, then <target> is taken to be a state key,
                       otherwise it is taken to be a file key. This *MUST* be
                       an authoritative key, and not an alias. Aliases can be
                       deleted using the 'alias' command

optional arguments:
  - -h, --help:           show this help message and exit
  - --no-save:            By default, the most recently deleted file or state key
                       is saved under the ~trash key (which is a reserved file
                       key as well as a reserved state key under all file
                       keys). Using the --no-save option disables this
                       behavior, however the deleted key will be immediately
                       and irrecoverably lost. ~trash should not be used for
                       permanent storage as it may be overwritten frequently.
                       To recover the ~trash *FILE* key, use '$ quicksave
                       recover'. To recover the ~trash *STATE* key, use '$
                       quicksave revert <filename> ~trash' then '$ quicksave
                       save <filename>'. Note that old aliases of the deleted
                       state key will not be recovered, and must be set
                       manually
  - -c, --clean-aliases:  If saving a deleted key to ~trash (ie: this option only
                       applies if the --no-save option is NOT provided) remove
                       all file aliases that have been made to point to ~trash

***

Note:
- While the default behavior is to always save deleted keys to the appropriate ~trash key, ~trash should not be relied upon for long term storage.  It is merely a failsafe for accidentally deleted keys, and data cannot be guaranteed to remain forever.  Subsequent uses of delete-key will overwrite the appropriate ~trash key, and the clean command with the `-t` option will remove all ~trash keys (the ~trash file key and any ~trash state keys).
<br>You can override this behavior by setting 'delete.trash' to 0, in the config: `$ quicksave config delete.trash 0`

***

Examples:
- Delete a file key: `$ quicksave delete-key foo`
 - Deletes the file key _foo_ and stores its data in the ~trash key.
- Delete a state key: `$ quicksave delete-key foo bar`
 - Deletes the state key _bar_ under the file key _foo_ and stores its data in the ~trash key