##### quicksave save
usage: quicksave save [-h] [-k FILE_KEY] [-f] [--allow-duplicate]
                      filename [aliases [aliases ...]]

Saves the current state of the file to the set of versions for this file.
Quicksave will attempt to infer the file key if one is not provided
explicitly. A new unique state key will be automatically generated, but this
key can also be aliased by the sha-256 hash of the file contents (and just the
first 7 characters iff that is unique under this file key) and any user
defined aliases. The following state keys are reserved for special use:
['~stash', '~trash']. Returns the file key (iff it was inferred), the new
state key, and a list of aliases

positional arguments:
  - filename:              The file to save. Iff the filename differs from the
                        original filename for the file key, it will be added
                        as an alias to the new state key.
  - aliases:               A list of user-defined aliases for the current state.
                        Quotes must be used to surround any aliases containing
                        spaces. Aliases must be unique under this file key.
                        Non-unique aliases are ignored, but if any aliases are
                        provided, at least one must be unique or the operation
                        will be canceled.

optional arguments:
  - -h, --help:            show this help message and exit
  - -k FILE_KEY, --file-key FILE_KEY:
                        The file key linked to the set of states to save this
                        file in. If the file key is not specified it will be
                        inferred by the full filepath or the filename (in that
                        order). If neither the filepath nor the filename match
                        any file key aliases in this database, quicksave will
                        require the user to provide this option.
  - -f, --force:           Overwrite any existing state aliases. The
                        automatically generated state key will always be
                        unique but the 7 character sha-256 prefix and any user
                        aliases will overwrite existing state aliaes.
  - --allow-duplicate:     Save the state even if an identical state exists.

Notes:
 - While the 7 character hash prefixes are automatically assigned as aliases, that alias is removed in the unlikely event that a new state (under the same file key) has the same prefix.  Quicksave assumes that if the files are unique, then the sha256 hash is unique, so the full hashses of both states will remain assigned, but the prefix will not.  You may, however, use the alias command to manually reassign the prefix to one of the states.
 - Just as with the revert command, revert will attempt to infer a file key based on the absolute file path and the base filename of the target file. See [the main page](https://github.com/agraubert/quicksave/wiki#a-note-on-key-inference) for a full description of key inference.

Examples:
 - `$ quicksave save foo.txt bar baz` (assume the file has been modified and is unique from any other saved state)
  - First checks the absolute filepath and the filename for foo.txt to see if they match a registered file key
  - If they don't match, require the user to set a key explicitly with the `-k <key>` option
  - If they match, then save the current state of foo.txt as a new state under the matching key, assigning the aliases bar and baz to this state. 
  - Also assign the full sha256 hash as a hidden alias (because that's just _too_ long to display) and the first 7 characters (iff unique)
 - `$ quicksave save foo.txt bar blarg` (assume the file has been modified and is unique from any other saved state)
  - Again, attempt to infer the file key as above.
  - This time, the alias bar has already been taken (above example), so it is ignored.  The blarg alias is still available, so it is assigned.
 - `$ quicksave save foo.txt --allow-duplicate` (assume the file has *NOT* been modified)
  - Again, attempt to infer the file key as above.
  - Since the --allow-duplicate flag has been set, ignore the fact that the file matches an existing state and save it anyways.  The full hash will remain an alias for the original state, but the 7 character prefix will now be removed.  Using the clean command with the `-d` flag will automatically reassign the hash prefix when removing the duplicate state
 - `$ quicksave save bar.txt -k foo.txt` (Assume bar.txt is not registered)
  - Explicitly use the file key for foo.txt (remember, the filename and filepaths of a registered file become file key aliases, so `foo.txt` is a valid alias).
  - Save the state of bar.txt to foo.txt's file key
