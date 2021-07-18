#### Status: Proposal

## Requirements

### serve

- 🆕 🔬 The serve script **MUST** alert the user once the server is functional, providing a link to the served port.
- 🆕 🔬 The serve script **MUST** create a server on localhost:0, unless a port is specified in a locally defined scripts.toml file.
- 🆕 🔬 The serve script **MUST** check the local scripts.toml file for the port to be used for serving as a default.
- 🆕 🔬 The serve script **MUST** check the local scripts.toml file for the "disable refresh" setting to determine whether or not the server should refresh on changes.
- 🆕 🔬 By creating a connection to localhost:0 ,the serve script **MUST** pick a random localhost port to serve on, so long as that port is not in use.
- 🆕 🔬 The serve script **MUST** provide an error message if the server could not be created.
- 🆕 🔬 The serve script **MUST** exit the process if the server could not be created.
- 🆕 🔬 The serve script **MUST** automatically open localhost:0 in the default browser after the server has been created.
- 🆕 🔬 The serve script **MUST** refresh any open pages in the browser when a new build of the served application is detected.
- 🆕 🔬 The serve script **MUST** provide feedback in the form of error or warning messages if there are any issues serving any files.

### configuration
- 🆕 🔬 The serve script **MUST** provide a flag to set the port.
- 🆕 🔬 The serve script **MUST** provide a flag to disable refresh.