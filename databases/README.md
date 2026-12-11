# Databases

Status: topic outline. PostgreSQL is the initial database to explore.

## Topics to document as they arise

- PostgreSQL server/cluster, database, schema, and table.
- Roles, ownership, authentication, and privileges.
- Connection configuration, TLS, and network access.
- Runtime roles versus migration/administrative roles.
- Connections, pools, timeouts, and limits.
- Persistent storage, backups, and restoration.
- Logical dumps versus broader disaster-recovery strategies.
- Schema migrations and backward compatibility.
- Query behavior, indexes, and performance investigation.
- Recovery point and recovery time objectives.

## Practical ideas

Use a disposable local database and synthetic rows. Verify a role's allowed and denied operations. Take a backup, restore into another database, and compare the data.

Keep exact observations separate from predictions. A successful backup command alone does not demonstrate successful recovery.

## My notes

- [Azure PostgreSQL in a private VNet](azure-postgresql-private-vnet.md): completed setup steps, decisions, and generic commands.

