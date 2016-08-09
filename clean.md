##### quicksave clean
usage: quicksave clean [-h] [-t] [-d]

Cleans the database to reduce used space. If no flags are set, this is a no-
op. Each flag enables a different stage of cleaning

optional arguments:
  - -h, --help:         show this help message and exit
  - -t, --trash:        Cleans the ~trash file key, and the ~trash state keys for
                     all file keys. When a file or state key is deleted, the
                     ~trash key points to that data, and the previous key is
                     freed. The ~trash key is deleted by deleting a new key
                     (overwriting ~trash), manually using delete-key, or
                     with clean
  - -d, --deduplicate:  Scans the database for state keys which store identical
                     states of a file under the same file key. Removes all but
                     one state key from each set of duplicates, and updates
                     all aliases of the deleted keys to point to the remaining
                     state key.
