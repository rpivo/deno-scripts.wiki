#### Status: Proposal

## Requirements

- 🆕 The deploy script **MUST** run the build script before deploying.
- 🆕 The deploy script **MUST** deploy the contents of the output folder to the given deploy location successfully.
- 🆕 The deploy script **MUST** alert the user when deployment has started.
- 🆕 The deploy script **MUST** alert the user when deployment has completed.
- 🆕 The deploy script **MUST** an error has occurred during deployment, making the deployment unsuccessful.
- 🆕 The deploy script **MUST** invoke a prompt session, asking the user where they would like to deploy if the deployment location can't be inferred by other means. This prompt session **SHOULD** be handled by another module.
- 🆕 The deploy script **MUST** check a scripts config TOML file at the root of a project for deployment config information before asking the user where they would like to deploy to.

## Details

- The user **MAY** create a scripts config TOML file at the root of a project that contains deployment location information.