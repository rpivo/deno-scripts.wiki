#### Status: Proposal

## Requirements

- 🆕 &nbsp; The build script **MUST** run the clean script before building.
- ✅ 🔬 The build script **MUST** lint all source code before building.
- 🆕 &nbsp; The build script **MUST** alert the user when linting has started.
- 🆕 &nbsp; The build script **MUST** alert the user when linting is complete.
- 🆕 &nbsp; The build script **MUST** format all source code before building.
- 🆕 &nbsp; The build script **MUST** alert the user when formatting has started.
- 🆕 &nbsp; The build script **MUST** alert the user when formatting is complete.
- 🆕 &nbsp; The build script **MUST** alert the user when building has started.
- 🆕 &nbsp; The build script **MUST** alert the user when building is complete.
- 🆕 &nbsp; The build script **MUST** alert the user when building is unsuccessful, providing as much information as possible.
- 🆕 &nbsp; The build script **MUST** exit the process and display an error for the user if an unfixable error is found while linting or formatting.
- 🆕 &nbsp; The build script **MUST** bundle all source code after linting and formatting.
- 🆕 &nbsp; The build script **MUST** deposit the bundled code in the "dist" folder after bundling.
- 🆕 &nbsp; The build script **SHOULD** provide a flag to set the target folder to deposit the bundled files.
- 🆕 &nbsp; The build script **SHOULD** provide a flag to set the source folder to be built.
- 🆕 The build script **MUST** allow the use of all native Deno flags for the native Deno `bundle` script. This script is merely a wrapper for `Deno bundle`.