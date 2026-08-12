# AAP 2.6 External PostgreSQL — Manual Guide (Containerized)

This guide is for operators who want to deploy an external PostgreSQL database for **containerized** Ansible Automation Platform 2.6 and (optionally) migrate data **by hand**. Every step uses standard tools: `podman`, `systemctl`, `psql`, `pg_dump`, `pg_restore`, and inventory edits. It does not use helper scripts from this repository.

Replace placeholders such as `<external-db-host>`, `<source-db-host>`, `<aap-inventory>`, and passwords with values from your environment.

Passwords must not contain `'`, `"`, or `\`.

---

## Overview

| Goal | Summary |
| --- | --- |
| External database | PostgreSQL you own (standalone container or any customer-managed Postgres 15+) |
| AAP connection | Inventory `[all:vars]` — admin credentials **or** per-component `*_pg_*` variables |
| Migration | Manual dump → restore → keep `SECRET_KEY` values → remove `[database]` → re-run install |

**Two paths after the database is running:**

- **Path A — Migration:** Existing data in installer-managed Postgres → dump, restore, preserve secret keys, switch inventory.
- **Path B — Fresh install:** No existing data → create empty databases (or use admin creds), then install AAP.

---

## Prerequisites

- [ ] RHEL 9.4+ (or RHEL 10 where supported) if you deploy Postgres with Podman
- [ ] Network access from every AAP node to the external DB on port `5432`
- [ ] Red Hat pull access to `registry.redhat.io` if you use the Red Hat Postgres image
- [ ] Free disk for dump files ≥ combined size of all AAP databases
- [ ] Containerized AAP 2.6 installer available
- [ ] Client tools: `psql`, `pg_dump`, `pg_restore` (PostgreSQL 15 tools recommended)

**AAP external database requirements:**

- PostgreSQL 15 (16/17 also supported for customer-provided DBs; use external backup/restore for those)
- ICU support
- `max_connections` ≥ 1024
- `hstore` on the automation hub database

Official docs: [Configure an external (customer provided) PostgreSQL database](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/install-assembly_setup_postgresql_ext_database).

---

## Phase 1 — Deploy external PostgreSQL

You may use any customer-managed PostgreSQL that meets the requirements above. The example below runs Red Hat PostgreSQL 15 with Podman on a dedicated RHEL host.

### Step 1.1 — Log in to the registry (if needed)

```bash
podman login registry.redhat.io
```

### Step 1.2 — Create a data directory and start Postgres

```bash
sudo mkdir -p /var/lib/aap-external-postgres/data
sudo chown 26:26 /var/lib/aap-external-postgres/data

sudo podman run -d \
  --name aap-external-postgres \
  --restart=always \
  -e POSTGRESQL_ADMIN_PASSWORD='<postgres-admin-password>' \
  -e POSTGRESQL_MAX_CONNECTIONS=1024 \
  -e POSTGRESQL_LOG_DESTINATION=/dev/stderr \
  -p 5432:5432 \
  -v /var/lib/aap-external-postgres/data:/var/lib/pgsql/data:Z \
  registry.redhat.io/rhel9/postgresql-15:latest
```

Optional (survive reboot with a systemd unit):

```bash
sudo podman generate systemd --new --name aap-external-postgres \
  > /etc/systemd/system/aap-external-postgres.service
sudo systemctl daemon-reload
sudo systemctl enable --now aap-external-postgres.service
```

### Step 1.3 — Verify

```bash
podman exec aap-external-postgres \
  psql -U postgres -d postgres -c 'SELECT version();'

pg_isready -h <external-db-host> -p 5432 -U postgres
```

### Step 1.4 — Record the hostname

Inventory `*_pg_host` values must resolve from every AAP component host. Use the DB server FQDN or a VIP. Avoid `localhost` unless all components share one growth node (not recommended for production).

---

## Phase 2 — Choose your database setup path

### Path A — Migrate from installer-managed Postgres

Do **not** create empty component databases before restore. The restore recreates them from dumps.

Continue at [Phase 3](#phase-3--migrate-data-path-a-only).

### Path B — Fresh databases

**Option 1 — Let the installer create databases (admin credentials)**

In the AAP inventory under `[all:vars]`:

```ini
postgresql_admin_username=postgres
postgresql_admin_password=<postgres-admin-password>
gateway_pg_host=<external-db-host>
controller_pg_host=<external-db-host>
hub_pg_host=<external-db-host>
eda_pg_host=<external-db-host>
```

Do **not** include a `[database]` group. The admin user must have `SUPERUSER`.

Skip to [Phase 4](#phase-4--configure-containerized-aap-inventory).

**Option 2 — Pre-create users and databases yourself**

Connect as the Postgres superuser and run:

```bash
PGPASSWORD='<postgres-admin-password>' psql \
  -h <external-db-host> -U postgres -d postgres
```

Then execute:

```sql
CREATE USER gateway WITH PASSWORD '<gateway-password>' CREATEDB;
CREATE DATABASE gateway OWNER gateway;

CREATE USER awx WITH PASSWORD '<controller-password>' CREATEDB;
CREATE DATABASE awx OWNER awx;

CREATE USER pulp WITH PASSWORD '<hub-password>' CREATEDB;
CREATE DATABASE automationhub OWNER pulp;
\c automationhub
CREATE EXTENSION IF NOT EXISTS hstore;

CREATE USER eda WITH PASSWORD '<eda-password>' CREATEDB;
CREATE DATABASE eda OWNER eda;
```

Adjust database and username names if your site standard differs. Confirm `hstore`:

```bash
PGPASSWORD='<postgres-admin-password>' psql \
  -h <external-db-host> -U postgres -d automationhub \
  -c "SELECT * FROM pg_extension WHERE extname = 'hstore';"
```

Skip to [Phase 4](#phase-4--configure-containerized-aap-inventory).

---

## Phase 3 — Migrate data (Path A only)

Work through every component you actually deploy: typically **gateway**, **controller**, **hub**, and **eda**.

Use a working directory for dump files, for example:

```bash
mkdir -p ~/aap-db-migration
cd ~/aap-db-migration
```

### Step 3.1 — Stop AAP writers

Stop application services so nothing writes during restore. Exact unit or container names vary by topology.

```bash
sudo systemctl stop automation-gateway automation-controller \
  automation-hub automation-eda
```

Or stop the Podman containers for those services. Leave the **source** Postgres running until dumps finish.

### Step 3.2 — Identify source databases and credentials

List databases on the source:

```bash
PGPASSWORD='<source-admin-password>' psql \
  -h <source-db-host> -U postgres -d postgres -c '\l+'
```

Also read the current inventory (or container settings) and write down, for each component:

| Component | Database | Username | Password |
| --- | --- | --- | --- |
| gateway | e.g. `gateway` | e.g. `gateway` | … |
| controller | e.g. `awx` | e.g. `awx` | … |
| hub | e.g. `automationhub` | e.g. `pulp` | … |
| eda | e.g. `eda` | e.g. `eda` | … |

You can confirm live settings from component nodes, for example:

```bash
podman exec -it automation-controller-task bash -c \
  "awx-manage print_settings | grep '^DATABASES'"

podman exec -it automation-hub-api bash -c \
  "pulpcore-manager diffsettings | grep '^DATABASES'"

podman exec -it automation-gateway bash -c \
  "aap-gateway-manage print_settings | grep '^DATABASES'"
```

### Step 3.3 — Dump each database

Red Hat–aligned dump flags: `pg_dump --clean --create -Fc`.

Repeat for every component (example for gateway):

```bash
PGPASSWORD='<gateway-password>' pg_dump \
  -h <source-db-host> \
  -p 5432 \
  -U <gateway-username> \
  -d <gateway-database> \
  --clean --create -Fc \
  -f gateway.pgc

sha256sum gateway.pgc > gateway.pgc.sha256
```

Controller:

```bash
PGPASSWORD='<controller-password>' pg_dump \
  -h <source-db-host> -p 5432 \
  -U <controller-username> -d <controller-database> \
  --clean --create -Fc -f controller.pgc
sha256sum controller.pgc > controller.pgc.sha256
```

Hub:

```bash
PGPASSWORD='<hub-password>' pg_dump \
  -h <source-db-host> -p 5432 \
  -U <hub-username> -d <hub-database> \
  --clean --create -Fc -f hub.pgc
sha256sum hub.pgc > hub.pgc.sha256
```

EDA (if used):

```bash
PGPASSWORD='<eda-password>' pg_dump \
  -h <source-db-host> -p 5432 \
  -U <eda-username> -d <eda-database> \
  --clean --create -Fc -f eda.pgc
sha256sum eda.pgc > eda.pgc.sha256
```

If component users cannot run `--create` dumps, dump as the Postgres admin user instead (same flags, `-U postgres`).

### Step 3.4 — Restore into the external Postgres

Red Hat–aligned restore flags: `pg_restore --clean --create --no-owner`.

Optional but recommended: drop the target database first if it already exists.

Gateway example:

```bash
PGPASSWORD='<postgres-admin-password>' dropdb \
  -h <external-db-host> -p 5432 -U postgres --if-exists <gateway-database>

PGPASSWORD='<postgres-admin-password>' pg_restore \
  --clean --create --no-owner \
  -h <external-db-host> -p 5432 \
  -U postgres -d postgres \
  gateway.pgc
```

Repeat with `controller.pgc`, `hub.pgc`, and `eda.pgc` (and the matching database names).

After restoring hub, ensure `hstore` exists:

```bash
PGPASSWORD='<postgres-admin-password>' psql \
  -h <external-db-host> -U postgres -d <hub-database> \
  -c 'CREATE EXTENSION IF NOT EXISTS hstore;'
```

Verify:

```bash
PGPASSWORD='<postgres-admin-password>' psql \
  -h <external-db-host> -U postgres -d postgres -c '\l+'
```

### Step 3.5 — Keep the same DB names and credentials

After migration, **only the host (and possibly port) changes**. Reuse:

- Database names
- Usernames
- Passwords

from the source environment in the new inventory.

### Step 3.6 — Preserve component `SECRET_KEY` values (mandatory)

Sensitive fields in each restored database (credentials, tokens, and related secrets) are encrypted with that component’s Django `SECRET_KEY`. If those keys change after cutover, AAP cannot decrypt existing secrets.

**Do not** let the installer generate new secret keys for components whose databases you restored.

On the relevant source nodes (as root), capture:

```bash
podman secret inspect --showsecret --format '{{.SecretData}}' gateway_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' controller_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' hub_secret_key
podman secret inspect --showsecret --format '{{.SecretData}}' hub_database_fields
podman secret inspect --showsecret --format '{{.SecretData}}' eda_secret_key
```

Store the values securely (for example in an Ansible vault file). You will set:

| Inventory / installer variable | Source Podman secret |
| --- | --- |
| `gateway_secret_key` | `gateway_secret_key` |
| `controller_secret_key` | `controller_secret_key` |
| `hub_secret_key` | `hub_secret_key` |
| `__hub_database_fields` | `hub_database_fields` |
| `eda_secret_key` (if EDA is used) | `eda_secret_key` |

Background: [How Ansible Automation Platform manages secrets](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/secure-ref_aap_operational_secrets) and [export secrets from a containerized source](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/migrate-assembly_source_containerized).

---

## Phase 4 — Configure containerized AAP inventory

### Step 4.1 — Remove the installer-managed database group

Delete the entire `[database]` section from the inventory. That group defines AAP-managed Postgres. Leaving it in place causes the installer to keep managing a local database.

### Step 4.2 — Point components at the external database

Edit `[all:vars]` (prefer vault for passwords and secret keys).

**Path A / pre-created DB example:**

```ini
[all:vars]
gateway_pg_host=<external-db-host>
gateway_pg_port=5432
gateway_pg_database=<gateway-database>
gateway_pg_username=<gateway-username>
gateway_pg_password=<gateway-password>
gateway_pg_sslmode=prefer

controller_pg_host=<external-db-host>
controller_pg_port=5432
controller_pg_database=<controller-database>
controller_pg_username=<controller-username>
controller_pg_password=<controller-password>
controller_pg_sslmode=prefer

hub_pg_host=<external-db-host>
hub_pg_port=5432
hub_pg_database=<hub-database>
hub_pg_username=<hub-username>
hub_pg_password=<hub-password>
hub_pg_sslmode=prefer

eda_pg_host=<external-db-host>
eda_pg_port=5432
eda_pg_database=<eda-database>
eda_pg_username=<eda-username>
eda_pg_password=<eda-password>
eda_pg_sslmode=prefer
```

**Path A — also set preserved secret keys:**

```ini
gateway_secret_key=<source-gateway-secret-key>
controller_secret_key=<source-controller-secret-key>
hub_secret_key=<source-hub-secret-key>
__hub_database_fields=<source-hub-database-fields-key>
eda_secret_key=<source-eda-secret-key>
```

**Path B — admin creates DBs** (no per-component passwords required up front):

```ini
postgresql_admin_username=postgres
postgresql_admin_password=<postgres-admin-password>
gateway_pg_host=<external-db-host>
controller_pg_host=<external-db-host>
hub_pg_host=<external-db-host>
eda_pg_host=<external-db-host>
```

### Step 4.3 — Re-run the containerized installer

From the AAP installer directory:

```bash
ansible-playbook -i <aap-inventory> ansible.containerized_installer.install
```

If secret keys live in a separate vault/vars file:

```bash
ansible-playbook -i <aap-inventory> \
  -e @vault-secrets.yml \
  --ask-vault-pass \
  ansible.containerized_installer.install
```

---

## Phase 5 — Cutover and validation

- [ ] Platform gateway UI loads and login works
- [ ] Automation controller lists jobs, templates, and inventories
- [ ] Machine/cloud credentials and other encrypted secrets still work (proves `SECRET_KEY` reuse on Path A)
- [ ] Automation hub serves collections
- [ ] EDA activates rules (if enabled)
- [ ] Run a simple job end-to-end

Only after validation, decommission the old installer-managed Postgres (take a final backup first if required by policy).

---

## Optional — mTLS to the external database

To enforce mutual TLS from components to Postgres, set per-component inventory variables such as:

```ini
gateway_pg_cert_auth=true
gateway_pg_tls_cert=/path/to/gateway.cert
gateway_pg_tls_key=/path/to/gateway.key
gateway_pg_sslmode=verify-full
```

Repeat for `controller_`, `hub_`, and `eda_` with distinct certificates. Configure the external database independently to accept mTLS.

---

## Troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Installer still deploys Postgres | `[database]` group still present | Remove the group and re-run install |
| Hub fails during migration/install | Missing `hstore` | `CREATE EXTENSION hstore;` on the hub database |
| Credentials / tokens fail after restore | New or missing `SECRET_KEY` | Reuse source `*_secret_key` and hub DB field key; do not regenerate |
| AAP cannot connect | Firewall, DNS, or wrong host | From an AAP node: `nc -zv <external-db-host> 5432` |
| Restore errors on existing objects | Target DB conflict | `dropdb --if-exists` then `pg_restore` again |
| Password rejected by installer | Disallowed characters | Avoid `'`, `"`, and `\` |
| Image pull failures | Registry auth | `podman login registry.redhat.io` |

---

## Checklist summary

**Deploy external Postgres**

- [ ] Postgres running and reachable on `5432`
- [ ] `max_connections` ≥ 1024
- [ ] Hostname documented for inventory

**Migrate (Path A)**

- [ ] AAP writers stopped
- [ ] Per-component dumps created and checksummed
- [ ] Restored to external Postgres
- [ ] Hub `hstore` enabled
- [ ] Same DB names/users/passwords retained
- [ ] Source `SECRET_KEY` / hub DB field keys captured and reused

**Cutover**

- [ ] `[database]` removed from inventory
- [ ] External `*_pg_*` (or admin) vars set
- [ ] Preserved `*_secret_key` values set (Path A)
- [ ] Installer re-run
- [ ] Components validated (including encrypted credentials)
- [ ] Old Postgres decommissioned (optional)
