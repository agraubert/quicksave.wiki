##### quicksave config
usage: quicksave config [-h] [--global] [--clear] key [value]

Sets or checks the current configuration of quicksave

positional arguments:
  - key         The name of the setting to check or set
  - value       The value to set. If not specified, read the current setting

optional arguments:
  - -h, --help:  show this help message and exit
  - --global:    Saves the setting to the global configuration instead of the
              current database's configuration. This does not apply when
              reading configuration (when reading configuration, both global
              and database values are displayed).
  - --clear:     Clear the provided key from the database configuration. This
              does not apply when setting configuration
  - -l, --list:   List all configuration keys in use.  The 'key' argument is not required when this option is present

---

Config values used by quicksave:

 - `delete.trash` : A value of 1 (default) or 0 will, respectively, enable or disable automatically saving deleted keys to the ~trash key.
 - `revert.stash` : A value of 1 (default) or 0 will, respectively, enable or disable automatically saving the state of a file to the ~stash key prior to reverting.
 - `inference.norecord` : A value of 1 or 0 (default) will, respectively, prevent or allow the register command to create file key aliases for filepath or filename inference when those inference types are disabled.
 - `inference.path` : A value of 1 (default) or 0 will, respectively, enable or disable the system of inferring file keys via filepath alias.  If this is set to 0 **and** `inference.norecord` is set to 1, this will also prevent filepath aliases from being created when registering new files.
 - `inference.name` : A value of 1 (default) or 0 will, respectively, enable or disable the system of inferring file keys via filename alias.  If this is set to 0 **and** `inference.norecord` is set to 1, this will also prevent filename aliases from being created when registering new files.