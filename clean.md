##### quicksave clean
usage: quicksave clean [-h] [-t] [-d] [-w] [-a] [-s] [-r]

Cleans the database to reduce used space. If no flags are set, this is a no-
op. Each flag enables a different stage of cleaning

optional arguments:
  - -h, --help:            show this help message and exit
  - -t, --trash:           Cleans the ~trash file key, and the ~trash state keys
                        for all file keys. When a file or state key is
                        deleted, the ~trash key points to that data, and the
                        previous key is freed. The ~trash key is deleted by
                        deleting a new key (overwriting ~trash), or manually
                        using delete-key or clean
  - -d, --deduplicate:     WARNING: deduplication may take a very long time,
                        depending on the size of your database as it must
                        compute hashes for every single state of every single
                        file in the database. Scans the database for state
                        keys which store identical states of a file under the
                        same file key. Removes all but one state key from each
                        set of duplicates, and updates all aliases of the
                        deleted keys to point to the remaining state key.
                        Deduplication will also replace any missing hash
                        aliases for all remaining states.
  - -w, --walk-database:   Checks the database file manifest against the list of
                        files visible within the directory. Files found in the
                        database directory that do not exist in the manifest
                        are deleted. Files listed in the manifest which cannot
                        be found in the directory will have their
                        corresponding state key (and its aliases) deleted
  - -a, --aliases:         Checks for and removes any aliases which point to
                        invalid or nonexistent keys
  - -s, --states:          Checks for and removes any state keys/aliases with
                        missing parent file keys
  - -r, --rebuild-file-index:
                        Checks the file index for each file key against the
                        filename registered to each state key. The file index
                        is rebuilt using this list of filenames.
  - --clean-all:           Runs all cleaning subroutines. Equivalent to -tdwasr

Note: 
* Due to how special state keys are handled, `~stash` and `~trash` state keys will not have hashes assigned (and therefore their states cannot be compared to other files). You may use `quicksave clean -d` to deduplicate the database, which will also reassign hashes to those states. However, this may create added difficulty when trying to revert and save the state in those keys.
* The clean command serves a broad purpose.  In general, the goal is always to reduce the size of the database by removing data where possible.  The --trash and --deduplicate flags do this by removing perfectly valid database entries which are deemed no longer needed.  The other flags, however, work by removing invalid data from the database.  Through normal use, only the --trash and --deduplicate flags should ever be needed, but if the database is externally modified, it can be helpful to use the other flags to clean up invalid data.