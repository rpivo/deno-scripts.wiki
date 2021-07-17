#### Status: Proposal

## Requirements

- 🆕 🔬 The runCommand function **MUST** call the log function if the `Deno.run()` process produces a `stdout` with length.
- 🆕 🔬 The runCommand function **MUST** call the log function if the `Deno.run()` process produces a `stderr` with length.
- 🆕 🔬 The runCommand function **MUST** return a `status` object with a `success` key that is false when an error occurs during the `Deno.run()` process.
- 🆕 🔬 The runCommand function **MUST** return a `status` object with a `success` key that is true when the `Deno.run()` process finishes without error.
- 🆕 🔬 The runCommand function **MUST** close all Deno processes that were opened during its run.