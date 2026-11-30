# Learning roadmap

Use this as a reference while doing practical infrastructure work. Choose the topic needed by the current task; there is no need to finish a separate theoretical course before beginning.

## Work manually and document along the way

| Stage | Concepts to understand | Generic practical outcome | Where to write |
| --- | --- | --- | --- |
| 1 | Environments and isolation | Explain the boundaries between development, test, staging, and production | environments/ |
| 2 | Linux and runtime processes | Start a local service, inspect its process/listener, read logs, and stop it | linux/ |
| 3 | Networking | Trace a request through DNS, TCP, HTTP, and application routing | networking/ |
| 4 | Database access | Create an isolated local database and verify role permissions | databases/ |
| 5 | Hosting and configuration | Run an application with explicit nonproduction configuration | deployment/ |
| 6 | Cloud resources and identity | Understand resource types, permissions, network access, and estimated cost | cloud/ |
| 7 | DNS, reverse proxies, and TLS | Explain an HTTPS request and verify the relevant routing/certificate behavior | networking/ and deployment/ |
| 8 | Persistence and recovery | Write synthetic data, preserve it across restart, and restore a backup | databases/ |
| 9 | Observability | Use logs, metrics, and health checks to investigate a controlled local failure | observability/ and troubleshooting/ |
| 10 | Releases and migrations | Verify an application release and distinguish application rollback from data recovery | deployment/ and databases/ |

Record a decision when choosing between reasonable alternatives. Record a troubleshooting note when an observation changes your understanding.

## Automate later

| Stage | Topic | Practical outcome |
| --- | --- | --- |
| 11 | Shell scripts | Turn a known manual procedure into a script with explicit targets and verification |
| 12 | CI/CD | Build, check, and deploy an identifiable application version |
| 13 | Infrastructure as Code | Review a plan and reproduce approved nonproduction resources |
| 14 | Codex | Review generic documentation and help implement or review understood automation |

Add other tools when there is a concrete problem they help solve.

## Exit questions for any topic

- Can I explain the mechanism in my own words?
- Can I perform and verify a small example?
- Can I identify a failure and choose a useful next observation?
- Can I explain the limits and tradeoffs?
- Does my public note remain independent of private systems?

