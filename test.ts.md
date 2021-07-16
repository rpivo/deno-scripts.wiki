#### Status: Proposal

## Requirements

- 🆕 The test script **MUST** run all tests by default.
- 🆕 The test script **MUST** run with all permissions by default.
- 🆕 The test script **MUST** run with the `--quiet` flag by default.
- 🆕 The test script **MUST** be able to run a single test module in a given run.
- 🆕 The test script **MUST** be able to run a single test in a given run.
- 🆕 The test script **MUST** be able to print the name of the test module in the test output without the user having to identify which module the test comes from in the test output snippet.
- 🆕 The test script **MUST** allow the use of all native Deno flags for the native Deno `test` script. This script is merely a wrapper for `Deno test`.