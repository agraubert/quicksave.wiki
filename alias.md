##### quicksave alias
usage: quicksave alias [-h] [-d] link [target] [filekey]

Create, override, or delete an alias for a file or state key. The action taken
by this command depends on the specific command syntax: '$ quicksave alias \<link\>
\<target\>' creates or overwrites the file key alias \<link\> to point to the file
key (or alias) \<target\>. '$ quicksave alias -d \<link\>' deletes the file key alias
\<link\>. Cannot delete file keys (only aliases). '$ quicksave alias \<link\> \<target\>
\<filekey\>' creates or overwrites the state key alias \<link\> to point to the
state key (or alias) \<target\> under the file key \<filekey\>. '$ quicksave alias -d
\<link\> \<filekey\>' deletes the state key alias \<link\> under the file key
\<filekey\>. Cannot delete state keys (only aliases). To delete authoritative
file or state keys, use '$ quicksave delete-key \<file key\> [state key]'

positional arguments:
  - link:        The alias to create, overwrite, or delete.
  - target:      The target alias or key that \<link\> should point to
  - filekey:     The file key (or alias) containing the desired state key (or
              alias) \<targe\t>

optional arguments:
  - -h, --help:  show this help message and exit
  - -d:          Deletes the provided file or state alias

Note:
- Attempting to delete the `~last` file alias accomplishes nothing.  The alias is deleted, but then automatically reset afterwards as part of the regular function of ~last (it automatically updates to point to the most recently used file key, in this case the file key it was pointing to when deleted).  The ~stash state alias may be deleted if it is an alias (but it may be a key depending on the circumstances of the most recent revert command).  Note that you cannot manually create or overwrite any reserved keys or aliases.

Examples:
 - Create or overwrite a file alias: `$ quicksave alias foo bar`
  - Creates or overwrites the file alias _foo_ to point to the file key or alias _bar_
 - Delete a file alias: `$ quicksave alias -d foo`
  - Deletes the file alias _foo_
 - Create or overwrite a state alias: `$ quicksave alias foo bar baz`
  - Creates or overwrites the state alias _foo_ to point to the state _bar_ under the file key _baz_
 - Delete a state alias: `$ quicksave alias -d foo baz`
  - Deletes the state alias _foo_ under the file key _baz_