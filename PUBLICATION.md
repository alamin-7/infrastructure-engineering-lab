# Writing for a public repository

Publish general infrastructure knowledge using fictional examples and independent local experiments.

## Public material

- Concepts and explanations in your own words.
- Generic commands with clearly labeled placeholders.
- Independent configurations and scripts.
- Synthetic input data.
- Generic alternatives, constraints, and tradeoffs.
- Reproducible local troubleshooting examples.
- Measurements from independent exercises, with context and limitations.
- References to primary documentation.

## Keep outside this repository

- Employer or product names, implementation details, and internal diagrams.
- Real environment inventories, resource IDs, hostnames, domains, or repository URLs.
- Private source code, business rules, schemas, and operational records.
- Credentials, tokens, private keys, connection strings, or live data.
- Database dumps, Terraform state/plans, and unreviewed logs.

A public explanation should stand on its own. Use an independent example if explaining the private implementation would reveal its details.

## Placeholder convention

Use clear placeholders such as <resource-group>, <database-name>, <role-name>, and <api-host>. State which placeholders must be replaced before a command can run.

Use localhost or a reserved example domain such as example.test for fictional network examples.

## Evidence convention

Clearly distinguish:

- Observed: a result you actually obtained in an independent exercise.
- Expected: a prediction to check.
- Illustrative: an example written to explain the format.
- Not run: a proposed command or unexecuted procedure.

Before committing, inspect the files and staged changes. Ignore rules help reduce accidental additions but do not inspect or sanitize file contents.

## Adding these files to an existing repository

Extract the ZIP into a temporary directory, then copy its files into your repository root. If README.md or another file already exists, merge the content you want to keep.

The ZIP contains no Git history or remote configuration.

