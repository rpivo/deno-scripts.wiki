#### Status: Proposal

## Requirements

### install
- 🚧 🔬 The install script **MUST** install all available scripts in this repo if the `--scripts` flag is not used.
- 🆕 🔬 The install script **MUST** default to installing the scripts at /Users/deno/.deno/bin.
- 🆕 🔬 The install script **MUST** alert the user when installation has started.
- 🆕 🔬 The install script **MUST** alert the user when installation is complete.
- 🆕 🔬 The install script **MUST** alert the user when installation is unsuccessful, providing as much information as possible.
- 🆕 🔬 The install script **MUST** check to see if other scripts exist that have the same name as one of the scripts being installed.
- 🆕 🔬 The install script **MUST** alert the user when a script already exists with the same name as one of the scripts being installed.

### parseArguments
- ✅ 🔬 The parseArguments function **MUST** take all the arguments and generate an object of keys that represent flags and values that represent the values of these flags.
- 🆕 🔬 The parseArguments function **MUST** remove keys that do not have a value.

### config
- 🆕 🔬 The install script **MUST** generate a default scripts.toml file.
- 🆕 🔬 The install script **MUST** store the default scripts.toml file in Deno's default cache location.
- ✅ 🔬 The install script **MUST** allow the user to install scripts to a different location. Note that this is the equivalent as Deno's own `--root` flag for `deno install`.
- 🆕 🔬 The install script **MUST** allow the use of all native Deno flags for the native Deno `install` script. This script is merely a wrapper for `deno install`.
- 🆕 🔬 The install script **MUST** allow the user to install the script with a `--no-privileges` flag. This flag would turn off all privileges for install, which would force the user to manually set these privileges when calling scripts from the command line.
- 🆕 🔬 The install script **MUST** allow the user to type a different name in when there is a preinstalled script with the same name as one of the scripts currently being installed. The prompt script **MAY** be used for this purpose.
- 🆕 🔬 The install script **MUST** allow the use of a `--scripts` flag, which is a list of scripts to be installed.