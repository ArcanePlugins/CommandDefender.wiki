## Commands
(and the permissions required to run them)
* `/commanddefender`
  * View 'about' and 'available commands' for the plugin.
  * No permission required, available to all users.
* `/cmddefender reload`
  * Reload configuration files.
  * Requires permission `commanddefender.reload`
* `/cmddefender backup`
  * Backup configuration files.
  * Requires permission `commanddefender.backup`

## Permissions
(except for the ones already listed above)
* `commanddefender.bypass.*`
  * Bypass all blocked commands.
  * Given to operators by default.
* `commanddefender.bypass.<COMMAND>`
  * Bypass the certain command.
  * Not given to any players by default, however, operators have access to all blocked commands by default (see permission above this one).
* `commanddefender.*`
  * Contains all CommandDefender permissions.
  * Given to operators by default.