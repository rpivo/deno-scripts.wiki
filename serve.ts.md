#### Status: Proposal

## Requirements

- 🆕 &nbsp; The serve script **MUST** alert the user once the server is functional, providing a link to the served port.
- 🆕 &nbsp; The serve script **MUST** create a server on localhost:0.
- 🆕 &nbsp; By creating a connection to localhost:0 ,the serve script **MUST** pick a random localhost port to serve on, so long as that port is not in use.
- 🆕 &nbsp; The serve script **MUST** provide an error message if the server could not be created.
- 🆕 &nbsp; The serve script **MUST** exit the process if the server could not be created.
- 🆕 &nbsp; The serve script **MUST** automatically open localhost:0 in the default browser after the server has been created.
- 🆕 &nbsp; The serve script **MUST** refresh any open pages in the browser when a new build of the served application is detected.
- 🆕 &nbsp; The serve script **MUST** provide feedback in the form of error or warning messages if there are any issues serving any files.
- 🆕 &nbsp; The serve script **SHOULD** provide a flag to set the port.
- 🆕 &nbsp; The serve script **SHOULD** provide a flag to disable refresh.