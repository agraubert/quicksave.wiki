##### quicksave init
usage: quicksave init [-h] [database_path]

Initializes the quicksave database at the specified path. If the path does not exist, then create an empty database. If the path does exist, attempt to load an existing database.

alias command:
  - quicksave load-db [-h] [database_path]

positional arguments:
  - database_path:  The database path to initialize. If it exists, then load the database. If not, then create a new one. Defaults to `~/.quicksave_db`

optional arguments:
  - -h, --help:     show this help message and exit

Example:

* `$ quicksave init ~/testdb`
  - Sets ~/testdb to be the current database path (subsequent quicksave commands will refer to this database; use init again to change to a different path)
  - Loads the existing database at ~/testdb if it exists
  - Creates an empty database if the path doesn't exist