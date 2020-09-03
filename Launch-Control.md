We start and stop vernal_falls using `launchctl`.

Currently we use `load` and `unload` legacy commands. They always return 0 exit code regardless of errors.

We want to use `bootstrap` and `bootout` commands that properly report errors.

See also GUI utility: https://www.soma-zone.com/LaunchControl/

### Commands

* `launchctl error <error code>` - shows description of error
* `launchctl bootstrap gui/<userid> <path to plist file>` - start the service
* `launchctl bootout gui/<userid>/<service label>` - stop the service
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

#### Print output

See `launchctl print gui/$(id -u)/sparta_science.vernal_falls` 

Notice that Interactive flag is set:

```
launchctl print gui/502/sparta_science.vernal_falls
sparta_science.vernal_falls = {
	active count = 1
	copy count = 0
	one shot = 0
	path = /Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/sparta_science.vernal_falls.plist
	state = running

	program = /Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/vernal_falls/CURRENT/bin/vernal_falls
	arguments = {
		/Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/vernal_falls/CURRENT/bin/vernal_falls
		foreground
	}

	working directory = /Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/vernal_falls/CURRENT

	stdout path = /Users/Sparta/Library/Logs/com.spartascience.SpartaConnect/vernal_falls.log
	stderr path = /Users/Sparta/Library/Logs/com.spartascience.SpartaConnect/vernal_falls.log
	inherited environment = {
		SSH_AUTH_SOCK => /private/tmp/com.apple.launchd.TVaxrrGghF/Listeners
	}

	default environment = {
		PATH => /usr/bin:/bin:/usr/sbin:/sbin
	}

	environment = {
		VF_CONFIG => /Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/vernal_falls_config.yml
		SCAN_DIR => /Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/scan
		XPC_SERVICE_NAME => sparta_science.vernal_falls
	}

	domain = com.apple.xpc.launchd.user.domain.502.100008.Aqua
	asid = 100008
	minimum runtime = 10
	exit timeout = 5
	runs = 1
	successive crashes = 0
	pid = 41453
	immediate reason = speculative
	forks = 20
	execs = 10
	initialized = 1
	trampolined = 1
	started suspended = 0
	proxy started suspended = 0
	last exit code = (never exited)

	event triggers = {
		com.apple.launchd.PathState => {
			keepalive = 1
			service = sparta_science.vernal_falls
			stream = com.apple.fsevents.matching
			monitor = com.apple.UserEventAgent-Aqua
			descriptor = {
				"PathState" => {
					"/Users/Sparta/Library/Application Support/com.spartascience.SpartaConnect/vernal_falls_config.yml" => true
				}
			}
		}
	}

	endpoints = {
	}

	dynamic endpoints = {
	}

	pid-local endpoints = {
	}

	instance-specific endpoints = {
	}

	event channels = {
		"com.apple.fsevents.matching" = {
			port = 0x13395b
			active = 0
			managed = 1
			reset = 0
			hide = 0
		}
	}

	sockets = {
	}

	instances = {
	}

	spawn type = interactive
	spawn role = (null)
	jetsam priority = 3
	jetsam memory limit (active) = (unlimited)
	jetsam memory limit (inactive) = (unlimited)
	jetsamproperties category = daemon
	jetsam thread limit = 32
	cpumon = default

	properties = {
		partial import = 0
		launchd bundle = 0
		xpc bundle = 0
		keepalive = 0
		runatload = 1
		low priority i/o = 0
		low priority background i/o = 0
		dataless file mode = 0
		legacy timer behavior = 0
		exception handler = 0
		multiple instances = 0
		supports transactions = 0
		supports pressured exit = 0
		supports idle hysteresis = 0
		enter kdp before kill = 0
		wait for debugger = 0
		app = 0
		system app = 0
		creates session = 0
		inetd-compatible = 0
		inetd listener = 0
		abandon process group = 0
		one-shot = 0
		event monitor = 0
		penalty box = 0
		pended non-demand spawn = 0
		role account = 0
		launch only once = 0
		system support = 0
		app-like = 0
		inferred program = 1
		joins gui session = 0
		joins host session = 0
		parameterized sandbox = 0
		resolve program = 0
		abandon coalition = 0
		high bits aslr = 0
		extension = 0
		nano allocator = 0
		no initgroups = 0
		start on fs mount = 0
		endpoints initialized = 1
		is copy = 0
		disallow all lookups = 0
		system service = 0
		protected by submitter = 0
	}
}
```
