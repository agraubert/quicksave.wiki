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
  - --save, --trash:      Move the key and its data to ~trash instead of
                        deleting. Data can be recovered from the ~trash file
                        key by using quicksave recover. Data can be recovered
                        from ~trash state keys by using quicksave revert. Data
                        in a ~trash key will be deleted and overwritten when
                        another key is deleted and saved to ~trash
  - --no-save, --no-trash: Opposite of --save. Immediately and irrecoverably
                        delete the key.
  - -c, --clean-aliases:  If saving a deleted key to ~trash (ie: this option only
                       applies if the --no-save option is NOT provided) remove
                       all file aliases that have been made to point to ~trash

Note:
- ~trash should not be relied upon for long term storage.  It is merely a failsafe for accidentally deleted keys, and data cannot be guaranteed to remain forever.  Subsequent uses of delete-key will overwrite the appropriate ~trash key, and the clean command with the `-t` option will remove all ~trash keys (the ~trash file key and any ~trash state keys).
- If none of the `--[no-]stash` or `--[no-]trash` options are provided, quicksave will fall back to its default behavior of saving the selected key to an appropriate ~trash key (deleting the existing ~trash key, if necessary).  You can change the default behavior by setting the configuration key `delete.trash` to `0` or `1` which will disable or enable using ~trash, respectively.

Examples:
- Delete a file key: `$ quicksave delete-key foo`
 - Deletes the file key _foo_ and stores its data in the ~trash key.
- Delete a state key: `$ quicksave delete-key foo bar`
 - Deletes the state key _bar_ under the file key _foo_ and stores its data in the ~trash key