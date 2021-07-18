#### Status: Proposal

## Requirements

- 🆕 The deploy script **MUST** run the build script before deploying.
- 🆕 The deploy script **MUST** deploy the contents of the output folder to the given deploy location successfully.
- 🆕 The deploy script **MUST** alert the user when deployment has started.
- 🆕 The deploy script **MUST** alert the user when deployment has completed.
- 🆕 The deploy script **MUST** alert that an error has occurred during deployment, making the deployment unsuccessful.
- 🆕 The deploy script **MUST** check scripts.toml file for deployment config information before asking the user where they would like to deploy to.
- 🆕 The deploy script **MUST** error if no scripts.toml file is found with a deployment location, or if no target flag was passed in during deployment.
- 🆕 The deploy script **MUST** allow the user to pass in the deployment target as a flag.
