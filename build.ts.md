#### Status: Proposal

## Requirements

### build
- 🆕 🔬 The build script **MUST** alert the user when building has started.
- 🆕 🔬 The build script **MUST** alert the user when building is complete.
- 🆕 🔬 The build script **MUST** alert the user when building is unsuccessful, providing as much information as possible.
- 🆕 🔬 The build script **MUST** bundle all source code after linting and formatting.
- 🆕 🔬 The build script **MUST** deposit the bundled code in the target folder after bundling.

### clean
- 🆕 🔬 The build script **MUST** run the clean script before building.

### configuration
- 🆕 🔬 The build script **MUST** check scripts.toml to get the source folder of the project, if it exists.
- 🆕 🔬 The build script **MUST** check scripts.toml to get the target folder of the project, if it exists.
- 🆕 🔬 The build script **SHOULD** provide a flag to set the target folder to deposit the bundled files.
- 🆕 🔬 The build script **SHOULD** provide a flag to set the source folder to be built.
- 🆕 🔬 The build script **MUST** allow the use of all native Deno flags for the native Deno `bundle` script. This script is merely a wrapper for `Deno bundle`.

### error handling
- 🆕 🔬 The build script **MUST** exit the process and display an error for the user if an unfixable error is found while linting or formatting.

### format
- 🆕 🔬 The build script **MUST** format all source code before building.
- 🆕 🔬 The build script **MUST** alert the user when formatting has started.
- 🆕 🔬 The build script **MUST** alert the user when formatting is complete.

### lint
- 🆕 🔬 The build script **MUST** call the lint function before building.
- 🆕 🔬 The build script **MUST** alert the user when linting has started.
- 🆕 🔬 The build script **MUST** alert the user when linting is complete.
- ✅ 🔬 The lint function **MUST** lint all source code before building.