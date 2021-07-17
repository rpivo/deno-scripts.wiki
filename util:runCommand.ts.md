#### Status: Proposal

## Requirements

- 🆕 The runCommand function **MUST** call the log function if the `Deno.run()` process produces a `stdout` with length.
- 🆕 The runCommand function **MUST** call the log function if the `Deno.run()` process produces a `stderr` with length.