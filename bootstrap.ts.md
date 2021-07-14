#### Status: Proposal

## Requirements

- 🆕 🔬 The bootstrap script **MUST** install all available scripts in this repo, including the build, clean, serve, and test scripts.
- 🆕 🔬 The bootstrap script **MUST** default to installing the scripts at /Users/deno/.deno/bin.
- 🆕 🔬 The bootstrap script **MUST** alert the user when bootstrapping has started.
- 🆕 🔬 The bootstrap script **MUST** alert the user when bootstrapping is complete.
- 🆕 🔬 The bootstrap script **MUST** alert the user when bootstrapping is unsuccessful, providing as much information as possible.
- 🆕 🔬 The bootstrap script **SHOULD** check to see if other scripts exist that have the same name as one of the scripts being installed.
- 🆕 🔬 The bootstrap script **SHOULD** alert the user when a script already exists with the same name as one of the scripts being installed.
- 🆕 🔬 The bootstrap script **SHOULD** allow the user to type a different name in when there is a preinstalled script with the same name as one of the scripts currently being installed.