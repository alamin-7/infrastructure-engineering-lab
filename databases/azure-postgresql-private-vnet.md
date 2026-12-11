# Azure PostgreSQL in a private VNet

Completed test setup. Replace every `<placeholder>` before using a command; these are generic command patterns, not saved environment values.

## Steps and decisions

1. Created a test resource group — keep test resources together.
2. Chose a region aligned with related resources — keep connected services in the same region.
3. Created a VNet with separate application, PostgreSQL, and management VM subnets — separate their network roles.
4. Delegated the application subnet to `Microsoft.Web/serverFarms` and the database subnet to `Microsoft.DBforPostgreSQL/flexibleServers` — allow each managed service to use its subnet.
5. Created PostgreSQL Flexible Server with private VNet access — keep the database off the public network. Selected PostgreSQL 16, Burstable B1ms, 32 GiB storage (P4, 120 IOPS), seven-day backup retention, and no high availability for this test instance.
6. Created a PostgreSQL private DNS zone and linked it to the VNet — resolve the database hostname from inside the VNet.
7. Created an Ubuntu 24.04 LTS management VM (Standard D2s_v3) in its own subnet, with a public IP and SSH key access — administer the private database from inside the VNet.
8. Allowed inbound SSH to the VM only from the administrator's source in the NSG — limit management access.
9. Fixed SSH access by checking the SSH service, correcting the NSG source, and restricting local private-key permissions; then connected to the VM.
10. Accessed the database through the management VM with pgAdmin and fixed private DNS resolution.
11. Restored the backup with `pg_restore` in pre-data, data, and post-data order, using one transaction — avoid a partial restore on failure.

## Generic commands

Run the DNS and restore commands from a host that can reach the private database, such as the management VM.

```sh
ssh -i <private-key> <vm-user>@<vm-public-ip>
nslookup <postgres-host>
pg_restore -h <postgres-host> -U <db-user> -d <database> \
  --section=pre-data --section=data --section=post-data \
  --single-transaction <backup-file>
```
