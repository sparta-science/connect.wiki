We start and stop vernal_falls using `launchctl`.

Currently we use `load` and `unload` legacy commands. They always return 0 exit code regardless of errors.

We want to use `bootstrap` and `bootout` commands that properly report errors.

See also GUI utility: https://www.soma-zone.com/LaunchControl/

### Commands

* `launchctl error <error code>` - shows description of error
* `launchctl bootstrap gui/<userid> <path to plist file>` - start the service
* `launchctl bootout gui/<userid> <path to plist file>` - stop the service
* `launchctl blame gui/<userid>/<service label>` - shows why service was launched
* `launchctl print gui/<userid>/<service label>` - show complete configuration


userid can be found by `id -u` command in terminal or `getuid()` POSIX function.

#### Common errors
* 36: Operation now in progress - `bootout` success, and sometimes exits with 0 when process is already stopped
* 37: Operation already in progress - e.g. starting service that is already running
* 3: No such process - e.g. attempting to boot out when process is not running: `Boot-out failed: 3: No such process`
* 5: Input/output error - attempting to bootstrap

##### Could no longer reproduce:
* 17: File exists - e.g. shows with stderr printing: `service already loaded`
* 113: Could not find specified service - e.g. when stopping service that is not running

### Examples

```
launchctl blame gui/502/sparta_science.vernal_falls
(not running)

launchctl blame gui/502/sparta_science.vernal_falls
speculative

launchctl blame gui/502/sparta_science.vernal_falls
xpc event

launchctl print gui/502/sparta_science.vernal_falls
sparta_science.vernal_falls = {
```
