# Infrastructure Learning

My personal notes on infrastructure concepts, decisions, commands, practical exercises, and troubleshooting.

I learn while configuring and operating infrastructure, then document the underlying ideas using generic examples. This repository is independent of any employer, product, or private environment.

## How I use this repository

1. Work on one concrete infrastructure task.
2. Learn the concepts needed to understand the task.
3. Perform the steps manually and verify the result.
4. Write a note in the relevant topic folder.
5. Record useful commands, tradeoffs, errors, and recovery steps.
6. Revisit the note when I can explain the mechanism more clearly.

The folders are a starting structure. Notes and completion records will grow from actual learning.

## Topic index

| Topic | Contents |
| --- | --- |
| [Linux](linux/README.md) | Processes, services, permissions, files, resources, and shell commands |
| [Networking](networking/README.md) | IPs, ports, DNS, HTTP, TLS, routing, and firewalls |
| [Databases](databases/README.md) | PostgreSQL, roles, connections, migrations, backups, and restoration |
| [Cloud](cloud/README.md) | Azure resources, hosting, networking, identities, storage, and cost |
| [Environments](environments/README.md) | Development, test, staging, production, configuration, and isolation |
| [Deployment](deployment/README.md) | Application hosting, containers, configuration, releases, and rollback |
| [Observability](observability/README.md) | Logs, metrics, traces, health checks, and alerts |
| [Decisions](decisions/README.md) | Generic design choices, alternatives, constraints, and tradeoffs |
| [Troubleshooting](troubleshooting/README.md) | Symptoms, hypotheses, investigation, fixes, and verification |
| [Automation](automation/README.md) | Later work: scripts, CI/CD, Infrastructure as Code, and Codex |

## Supporting material

- [Learning roadmap](ROADMAP.md): a reference sequence to consult as tasks arise.
- [Progress](PROGRESS.md): update only after doing the work.
- [Templates](templates/README.md): starting points for notes and records.
- [Examples](examples/README.md): fictional or independent local examples.
- [Scripts](scripts/README.md): add repeatable steps after understanding them manually.
- [Resources](resources/README.md): primary documentation.
- [Publication guide](PUBLICATION.md): keep the public material generic.

## Start writing

Choose a topic, create a descriptive Markdown file, and copy the relevant template into it. Add a link to the new file in that topic's README.

For example, a note about database roles could be named databases/postgresql-roles.md. A command reference could live beside it as databases/postgresql-commands.md.

There is no requirement to fill every template section at once. Mark unknowns and incomplete experiments explicitly.

## Scope

Use synthetic records, fictional scenarios, and placeholders for commands requiring resource names. Keep public explanations independent of private implementations.

Infrastructure is practiced manually first. Codex will be introduced later for reviewing notes and assisting with repeatable work that is already understood.

## Current status

This repository contains topic indexes, templates, a roadmap, and a completed [Azure PostgreSQL test setup note](databases/azure-postgresql-private-vnet.md). Other topics remain outlines until they are practiced and documented.

