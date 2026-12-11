# AAP 2.6 External PostgreSQL — Manual Guide (Containerized)

This guide deploys or connects to a customer-provided PostgreSQL database for
containerized Ansible Automation Platform (AAP) 2.6. It also provides a safe
manual migration path from an installer-managed PostgreSQL 15 database to an
external PostgreSQL 15, 16, or 17 database.

> **Important correction to the original migration flow:** a per-database
> `pg_dump` archive does **not** contain PostgreSQL roles. In addition,
> restoring with `--no-owner` makes the role that runs `pg_restore` own the
> restored objects. Therefore, create the component roles first and restore
> each component archive **as that component's role**, not as `postgres`.

Replace placeholders such as `<external-db-host>`, `<source-db-host>`, and
`<aap-inventory>` with values for the environment. Put passwords and secret
keys in an Ansible Vault file; do not leave them in shell history or a
world-readable inventory.

---

## 1. Scope and compatibility

| Topic | Requirement or decision |
| --- | --- |
| AAP-managed database | PostgreSQL 15 |
| Customer-provided external database | PostgreSQL 15, 16, or 17 with ICU support |
| Logical migration direction | A PostgreSQL 15 dump can be restored to PostgreSQL 16 |
| Target backup strategy | Use PostgreSQL 16 client tools or the database provider's tools for a PostgreSQL 16 target |
| Migration method | Per-component custom dumps, explicit target roles, and one restore per component role |

PostgreSQL 15 to PostgreSQL 16 is a supported **logical** dump/restore
direction. It does not explain errors such as `permission denied for table
django_migrations`; those indicate missing ownership or privileges.

AAP supports PostgreSQL 15, 16, and 17 for customer-provided databases. AAP's
bundled backup tooling uses PostgreSQL 15 client utilities, so it cannot take
database dumps from PostgreSQL 16 or 17. This is a future-backup limitation,
not a blocker for restoring a PostgreSQL 15 archive into PostgreSQL 16.

References:

- [AAP 2.6 external database requirements](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/install-ref_postgresql_requirements)
- [AAP 2.6 migration guide](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/pdf/ansible_automation_platform_migration/Red_Hat_Ansible_Automation_Platform-2.6-Ansible_Automation_Platform_migration-en-US.pdf#page=27)
- [PostgreSQL `pg_dump`](https://www.postgresql.org/docs/16/app-pgdump.html) and [PostgreSQL `pg_restore`](https://www.postgresql.org/docs/16/app-pgrestore.html)

---

## 2. Prerequisites

- A supported external PostgreSQL server with ICU support.
- DNS and firewall access from every AAP component host to the external server
  on port `5432` (or the selected port).
- `max_connections` set to at least `1024`.
- Enough storage for all database archives and a tested backup of the source.
- A working AAP 2.6 containerized installer and the existing inventory.
- PostgreSQL client tools compatible with the source server for dumping. For a
  PostgreSQL 15 source, use PostgreSQL 15 or later client tools.
- The source values for each component's database name, username, password,
  and `SECRET_KEY` values.

The usual component mapping is shown below. Confirm the actual names in the
current inventory before making any changes.

| Component | Typical database | Typical login role |
| --- | --- | --- |
| Platform gateway | `gateway` | `gateway` |
| Automation controller | `awx` | `awx` |
| Automation hub | `automationhub` | `pulp` |
| Event-Driven Ansible | `eda` | `eda` |

---

## 3. Prepare and validate the target database server

The external PostgreSQL service can run on bare metal, a VM, a managed service,
or a container. The database administrator is responsible for high availability,
TLS, backup, patching, and monitoring.

Validate the server before migration:

```bash
psql "host=<external-db-host> port=5432 user=postgres dbname=postgres" \
  -c 'SELECT version();'

pg_isready -h <external-db-host> -p 5432 -U postgres
```

As a PostgreSQL superuser, confirm the important settings:

```sql
SHOW max_connections;
SHOW password_encryption;
SELECT datname, datlocprovider FROM pg_database WHERE datname IN ('postgres', 'template1');
```

Use a hostname or virtual IP that resolves from all AAP nodes. Do not use
`localhost` for a multi-host deployment.

### Fresh installation only

If this is a new AAP installation rather than a migration, create the component
roles and databases with the expected ownership. Enable `hstore` in the hub
database.

```sql
CREATE ROLE gateway LOGIN PASSWORD '<gateway-password>';
CREATE DATABASE gateway OWNER gateway;

CREATE ROLE awx LOGIN PASSWORD '<controller-password>';
CREATE DATABASE awx OWNER awx;

CREATE ROLE pulp LOGIN PASSWORD '<hub-password>';
CREATE DATABASE automationhub OWNER pulp;
\c automationhub
CREATE EXTENSION IF NOT EXISTS hstore;

CREATE ROLE eda LOGIN PASSWORD '<eda-password>';
CREATE DATABASE eda OWNER eda;
```

Skip to [Configure the AAP inventory](#6-configure-the-aap-inventory) after
creating fresh databases.

---

## 4. Export the source databases (migration only)

### 4.1 Stop AAP writers

Stop the AAP services or containers on every component node. Keep the source
PostgreSQL server available until all dumps have completed and been verified.

```bash
sudo systemctl stop automation-gateway automation-controller \
  automation-hub automation-eda
```

Use the actual service or Podman container names for the topology.

### 4.2 Record the source connection settings

List source databases and confirm the names and owners:

```bash
PGPASSWORD='<source-admin-password>' psql \
  -h <source-db-host> -U postgres -d postgres -c '\\l+'
```

For each deployed component, record:

- database name;
- role name;
- role password (it must match the new inventory); and
- component `SECRET_KEY` value.

Capture the source secrets before the cutover. The exact secret names can vary
by topology, but a typical containerized deployment includes:

```bash
podman secret inspect --showsecret --format '{{.SecretData}}' gateway_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' controller_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' hub_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' hub_database_fields
podman secret inspect --showsecret --format '{{.SecretData}}' eda_secret_key
```

Store the results in an encrypted vault. Changing a component's `SECRET_KEY`
after moving its database prevents AAP from decrypting existing credentials and
tokens.

### 4.3 Create custom-format dumps

Create one archive per component. `--clean` is not meaningful while creating a
custom-format archive; it belongs on `pg_restore`.

```bash
mkdir -p ~/aap-db-migration
cd ~/aap-db-migration

PGPASSWORD='<gateway-password>' pg_dump \
  -h <source-db-host> -p 5432 -U gateway -d gateway \
  --create --format=custom --file=gateway.pgc
sha256sum gateway.pgc > gateway.pgc.sha256

PGPASSWORD='<controller-password>' pg_dump \
  -h <source-db-host> -p 5432 -U awx -d awx \
  --create --format=custom --file=controller.pgc
sha256sum controller.pgc > controller.pgc.sha256

PGPASSWORD='<hub-password>' pg_dump \
  -h <source-db-host> -p 5432 -U pulp -d automationhub \
  --create --format=custom --file=hub.pgc
sha256sum hub.pgc > hub.pgc.sha256

PGPASSWORD='<eda-password>' pg_dump \
  -h <source-db-host> -p 5432 -U eda -d eda \
  --create --format=custom --file=eda.pgc
sha256sum eda.pgc > eda.pgc.sha256
```

Create archives only for the components that are deployed. If a component role
cannot read all required objects, dump with the source PostgreSQL superuser
instead.

Verify the checksum after moving each archive to the restore host:

```bash
sha256sum --check gateway.pgc.sha256
pg_restore --list gateway.pgc | head
```

> `pg_dump` archives one database only. Do not expect these files to create the
> `gateway`, `awx`, `pulp`, or `eda` login roles on the target.

---

## 5. Restore each database with correct role ownership

Do **not** pre-create empty component databases for this migration. The archive
creates them. You must, however, create the login roles before restoring.

### 5.1 Create target component roles

On the target, connect as a PostgreSQL superuser and create the component
roles. Use the same passwords that will be stored in the AAP inventory.

```sql
CREATE ROLE gateway LOGIN PASSWORD '<gateway-password>';
CREATE ROLE awx     LOGIN PASSWORD '<controller-password>';
CREATE ROLE pulp    LOGIN PASSWORD '<hub-password>';
CREATE ROLE eda     LOGIN PASSWORD '<eda-password>';
```

If a role already exists, reset its password deliberately rather than ignoring
the mismatch:

```sql
ALTER ROLE gateway PASSWORD '<gateway-password>';
```

Avoid a blanket `pg_dumpall --roles-only` restore unless the database
administrator has reviewed every global role, membership, and privilege it
would import. Creating only the required AAP roles is safer.

### 5.2 Temporarily permit each role to create its database

The role running `pg_restore --create` needs `CREATEDB`. Grant this only for
the restore window.

```sql
ALTER ROLE gateway CREATEDB;
ALTER ROLE awx CREATEDB;
ALTER ROLE pulp CREATEDB;
ALTER ROLE eda CREATEDB;
```

### 5.3 Restore as the matching component role

Restore each archive while connected as the same role that should own its
database and objects. `--no-owner` now has the desired effect: the component
role owns the restored objects. `--if-exists` prevents harmless "does not
exist" messages on the first restore, and `--exit-on-error` fails promptly.

```bash
PGPASSWORD='<gateway-password>' pg_restore \
  --clean --if-exists --create --no-owner --exit-on-error \
  -h <external-db-host> -p 5432 -U gateway -d template1 \
  gateway.pgc

PGPASSWORD='<controller-password>' pg_restore \
  --clean --if-exists --create --no-owner --exit-on-error \
  -h <external-db-host> -p 5432 -U awx -d template1 \
  controller.pgc

PGPASSWORD='<hub-password>' pg_restore \
  --clean --if-exists --create --no-owner --exit-on-error \
  -h <external-db-host> -p 5432 -U pulp -d template1 \
  hub.pgc

PGPASSWORD='<eda-password>' pg_restore \
  --clean --if-exists --create --no-owner --exit-on-error \
  -h <external-db-host> -p 5432 -U eda -d template1 \
  eda.pgc
```

`template1` is only the initial connection database. With `--create`,
`pg_restore` creates and reconnects to the database recorded in the archive.

If the hub archive does not already contain `hstore`, ensure the extension is
available in the restored hub database:

```bash
PGPASSWORD='<postgres-admin-password>' psql \
  -h <external-db-host> -U postgres -d automationhub \
  -c 'CREATE EXTENSION IF NOT EXISTS hstore;'
```

### 5.4 Remove the temporary privilege and validate ownership

Once each restore succeeds, remove `CREATEDB`:

```sql
ALTER ROLE gateway NOCREATEDB;
ALTER ROLE awx NOCREATEDB;
ALTER ROLE pulp NOCREATEDB;
ALTER ROLE eda NOCREATEDB;
```

Confirm that every role can log in to its database before running the installer:

```bash
PGPASSWORD='<gateway-password>' psql \
  "host=<external-db-host> port=5432 user=gateway dbname=gateway" \
  -c 'SELECT current_user, current_database();'

PGPASSWORD='<controller-password>' psql \
  "host=<external-db-host> port=5432 user=awx dbname=awx" \
  -c 'SELECT current_user, current_database();'

PGPASSWORD='<hub-password>' psql \
  "host=<external-db-host> port=5432 user=pulp dbname=automationhub" \
  -c 'SELECT current_user, current_database();'
```

As a superuser, check the database owners:

```sql
SELECT datname, pg_get_userbyid(datdba) AS owner
FROM pg_database
WHERE datname IN ('gateway', 'awx', 'automationhub', 'eda')
ORDER BY datname;
```

The expected owners are `gateway`, `awx`, `pulp`, and `eda` respectively.

### 5.5 If the old, incorrect restore already ran

The safest recovery is to start the component database restore again from the
verified archive, using the procedure above. Do this only after confirming the
archive is usable and no newer writes exist on the incorrect target.

Do not rely on a broad `ALTER OWNER` script as the primary fix: it can miss
object types and creates an audit burden. If a repeat restore is impossible,
have the PostgreSQL administrator transfer ownership and review every
non-extension object, schema, database, privilege, and default privilege before
the AAP installer is run.

---

## 6. Configure the AAP inventory

Remove the entire `[database]` group. Leaving it in the inventory tells the
containerized installer to manage a local PostgreSQL server.

In `[all:vars]`, use the source database names, user names, passwords, and the
new external host. For a migrated deployment, also reuse the source secret
keys.

```ini
[all:vars]
gateway_pg_host=<external-db-host>
gateway_pg_port=5432
gateway_pg_database=gateway
gateway_pg_username=gateway
gateway_pg_password=<gateway-password>
gateway_pg_sslmode=prefer

controller_pg_host=<external-db-host>
controller_pg_port=5432
controller_pg_database=awx
controller_pg_username=awx
controller_pg_password=<controller-password>
controller_pg_sslmode=prefer

hub_pg_host=<external-db-host>
hub_pg_port=5432
hub_pg_database=automationhub
hub_pg_username=pulp
hub_pg_password=<hub-password>
hub_pg_sslmode=prefer

eda_pg_host=<external-db-host>
eda_pg_port=5432
eda_pg_database=eda
eda_pg_username=eda
eda_pg_password=<eda-password>
eda_pg_sslmode=prefer

gateway_secret_key=<source-gateway-secret-key>
controller_secret_key=<source-controller-secret-key>
hub_secret_key=<source-hub-secret-key>
__hub_database_fields=<source-hub-database-fields-key>
eda_secret_key=<source-eda-secret-key>
```

Use only the component variables applicable to the deployment. Prefer to keep
passwords and secret-key values in an encrypted vault file instead of inline in
the inventory.

Run the installer:

```bash
ansible-playbook -i <aap-inventory> \
  -e @vault-secrets.yml --ask-vault-pass \
  ansible.containerized_installer.install
```

---

## 7. Cutover validation

Before decommissioning the original database, validate all applicable items:

- Platform gateway loads and users can sign in.
- Automation controller shows existing job templates, inventories, and jobs.
- At least one existing encrypted credential works in a real job. This verifies
  that the source `SECRET_KEY` values were retained.
- Automation hub serves collections and has `hstore` available.
- Event-Driven Ansible activates a rulebook, if deployed.
- The AAP nodes can resolve and connect to the external database host.
- The PostgreSQL backup process for the target has been tested.

Take and verify a final source backup before decommissioning the installer-
managed database.

---

## 8. Troubleshooting

| Symptom | Likely cause | Corrective action |
| --- | --- | --- |
| `password authentication failed for user "gateway"` | Role missing or its password differs from `gateway_pg_password` | Create/reset the role password and test a `psql` login before the installer |
| `permission denied for table django_migrations` | Objects were restored as `postgres` because `--no-owner` was used with `-U postgres` | Re-restore the archive as the matching component role |
| `database ... does not exist` during a first clean restore | `--clean` attempted a drop on a database that does not yet exist | Use `--clean --if-exists --create` |
| Installer still deploys PostgreSQL | `[database]` remains in inventory | Remove the entire group and re-run the installer |
| Hub setup fails | `hstore` is not enabled | Create `hstore` in the hub database and verify it with `\\dx` |
| Existing credentials or tokens fail after cutover | A component `SECRET_KEY` changed | Restore the source secret-key values and rerun the installer |
| AAP cannot reach the external server | DNS, firewall, TLS, or incorrect host/port | Test from each AAP node with `pg_isready` and `psql` |
| AAP backup fails against a PostgreSQL 16 target | AAP's bundled PostgreSQL 15 tooling cannot dump PG16 | Use PostgreSQL 16 client tools or the external database backup solution |

---

## 9. Migration completion checklist

- [ ] Source writers stopped before dumping.
- [ ] A verified archive exists for every deployed component database.
- [ ] Target component roles exist and their passwords match the inventory.
- [ ] Each archive was restored as its matching component role.
- [ ] Temporary `CREATEDB` was removed after restore.
- [ ] Hub has `hstore`.
- [ ] Every component role can log in to its target database.
- [ ] The target database owners are the matching component roles.
- [ ] The original component secret keys are present in the new inventory/vault.
- [ ] `[database]` is absent from the inventory.
- [ ] AAP validation and an end-to-end job have succeeded.
- [ ] Target PostgreSQL backup and recovery have been tested.
