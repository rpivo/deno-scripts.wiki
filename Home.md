- [Guidelines](#Guidelines)
- [Document Maturity Levels](#Document-Maturity-Levels)
- [Requirement Statuses](#Requirement-Statuses)
- [Tests](#Tests)
- [Outline](#Outline)

## Guidelines

This wiki uses [RFC2119's keywords to indicate requirement levels](https://www.ietf.org/rfc/rfc2119.txt):

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

## Document Maturity Levels

Each document in this wiki shall be subject to maturity levels. These maturity levels take inspiration from [W3C's documentation on maturity levels](https://www.w3.org/2015/Process-20150901/#maturity-levels).

- **Working Draft**: The document is considered complete and wholly describes an API. The document is still subject to change, but the described specification completely outlines all requirements and considerations of the API.
- **Candidate Draft**: The document is essentially or mostly complete and is under review by the majority of the team.
- **Proposal**: The document is actively being worked on and is as of yet unfinished.
- **Note**: The document represents an idea that needs developing before it can be considered an active proposal.
- **Deprecation**: The document is phased out of use or is being phased out of use.

## Requirement Statuses

Additionally, each requirement **MUST** have an icon prefix that describes its status. **Note that these conditions are based on whether or not the requirement has written tests that expect the requirement to work, and not whether or not the requirement is actually implemented.**
- 🚧 &nbsp; This requirement is in progress or needs work.
- ❌ &nbsp; This requirement is deprecated.
- ⛔️ &nbsp; This requirement is blocked.
- ✅ &nbsp; This requirement is complete.
- 🆕 &nbsp; This requirement has not been started.

Additionally, all requirements in source code files **MUST** have an associated test. If the requirement has an associated test, the requirement **MUST** be prepended with the 🔬 icon.

## Tests

Tests should be written for all files that are written with a programming language. When tests are not required for a particular file, the reasons for this should be clearly stated in the wiki.

## Code Outline
- util
  - [log.ts](https://github.com/rpivo/deno-scripts/wiki/util:log.ts)
  - prompt.ts
  - [runCommand.ts](https://github.com/rpivo/deno-scripts/wiki/util:runCommand.ts)
- [build.ts](https://github.com/rpivo/deno-scripts/wiki/build.ts)
- clean.ts
- [deploy.ts](https://github.com/rpivo/deno-scripts/wiki/deploy.ts)
- [install.ts](https://github.com/rpivo/deno-scripts/wiki/install.ts)
- [serve.ts](https://github.com/rpivo/deno-scripts/wiki/serve.ts)
- [test.ts](https://github.com/rpivo/deno-scripts/wiki/test.ts)
- uninstall.ts
- update.ts

## Documents
- README.md: High-level documentation.
- scripts.toml: configuration file for each project that uses deno-scripts.