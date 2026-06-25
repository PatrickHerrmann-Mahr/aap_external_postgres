# AAP 2.6 External PostgreSQL — Step-by-Step Guide (OpenShift)

This guide describes how to run PostgreSQL 15 outside the AAP operator and connect Ansible Automation Platform 2.6 to it on **OpenShift**. It covers both a **fresh install** and a **migration from an operator-managed database**.

All cluster and database operations use `oc`. Use placeholders such as `<db-namespace>`, `<aap-namespace>`, and `<aap-cr-name>` with values from your own environment.

---

## Overview

| Goal | Summary |
| --- | --- |
| External database | PostgreSQL runs in its own StatefulSet, not managed by the AAP operator |
| AAP connection | Each component (gateway, controller, hub, EDA) gets a Kubernetes secret with host, port, database, username, and password |
| Migration | Dump data from the existing operator-managed postgres, restore into the new instance, then point AAP at the new host |

**Two paths after the database is running:**

- **Path A — Migration:** You already have data in an operator-managed postgres → dump, restore, switch AAP.
- **Path B — Fresh install:** No existing data → create empty databases, then install or reconfigure AAP.

---

## Prerequisites

Before you start, confirm:

- [ ] OpenShift cluster with `oc` access
- [ ] Red Hat subscription and pull access to `registry.redhat.io` for the PostgreSQL 15 image
- [ ] A storage class that supports `ReadWriteOnce` volumes
- [ ] Enough disk for database dumps (at least the size of all AAP databases combined)
- [ ] Permissions to create namespaces, StatefulSets, secrets, and bind Security Context Constraints
- [ ] AAP 2.6 operator installed in `<aap-namespace>`

**AAP database requirements (external):**

- PostgreSQL 15 (also supported: 16 or 17 with external backup/restore processes)
- ICU support
- `max_connections` ≥ 1024
- `hstore` extension on the automation hub database

---

## Phase 1 — Deploy the external PostgreSQL StatefulSet

### Step 1.1 — Prepare manifests

Replace all `<placeholders>` in the templates below before applying.

**Common placeholders:**

| Placeholder | Description |
| --- | --- |
| `<db-namespace>` | Namespace for the external database |
| `<aap-namespace>` | Namespace where AAP is installed |
| `<statefulset-name>` | StatefulSet name (pod will be `<statefulset-name>-0`) |
| `<headless-service-name>` | Headless Service name (must match `spec.serviceName`) |
| `<client-service-name>` | ClusterIP Service for AAP connections |
| `<service-account-name>` | ServiceAccount for the postgres pod |
| `<postgres-config-secret-name>` | Secret containing `postgres_admin_password` |
| `<scc-rolebinding-name>` | OpenShift SCC RoleBinding name |
| `<postgres-admin-password>` | Postgres superuser password |
| `<postgres-image>` | Full PostgreSQL 15 image reference |
| `<storage-size>` | PVC size (e.g. `8Gi`, `200Gi`) |
| `<storage-class-name>` | Optional storage class |
| `<image-pull-secret-name>` | Optional pull secret for `registry.redhat.io` |
| `<source-namespace>` | Namespace of the operator-managed source postgres |
| `<source-postgres-pod>` | Source postgres pod (e.g. `<source-statefulset-name>-0`) |
| `<source-postgres-service>` | Headless service for the source postgres StatefulSet |
| `<target-postgres-pod>` | Target postgres pod (e.g. `<statefulset-name>-0`) |
| `<source-component-secret>` | Operator secret with `database`, `username`, `password` keys |

Passwords must not contain single quotes, double quotes, or backslashes.

### Step 1.2 — Apply manifests

Apply resources in this order: namespace → ServiceAccount → secret → SCC RoleBinding (OpenShift) → services → StatefulSet.

#### Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/part-of: aap-external-database
```

#### Postgres admin secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <postgres-config-secret-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
type: Opaque
stringData:
  postgres_admin_password: <postgres-admin-password>
```

#### ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <service-account-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
```

#### SCC RoleBinding (OpenShift only)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: <scc-rolebinding-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:openshift:scc:nonroot-v2
subjects:
  - kind: ServiceAccount
    name: <service-account-name>
    namespace: <db-namespace>
```

#### Services

```yaml
# Headless service required by the StatefulSet pod DNS names.
apiVersion: v1
kind: Service
metadata:
  name: <headless-service-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
spec:
  clusterIP: None
  publishNotReadyAddresses: true
  selector:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
# Client-facing service. Point AAP external DB secrets at this hostname.
apiVersion: v1
kind: Service
metadata:
  name: <client-service-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
```

#### StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: <statefulset-name>
  namespace: <db-namespace>
  labels:
    app.kubernetes.io/name: postgresql-15
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: aap-external-database
spec:
  serviceName: <headless-service-name>
  replicas: 1
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
  selector:
    matchLabels:
      app.kubernetes.io/name: postgresql-15
      app.kubernetes.io/component: database
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgresql-15
        app.kubernetes.io/component: database
        app.kubernetes.io/part-of: aap-external-database
    spec:
      serviceAccountName: <service-account-name>
      terminationGracePeriodSeconds: 60
      # Uncomment if your cluster needs pull credentials for registry.redhat.io.
      # imagePullSecrets:
      #   - name: <image-pull-secret-name>
      securityContext:
        fsGroup: 26
        # Required on OpenShift 4.18+ when restricted-v3 is evaluated.
        hostUsers: false
      containers:
        - name: postgres
          image: <postgres-image> # 'registry.redhat.io/rhel9/postgresql-15..'
          imagePullPolicy: IfNotPresent
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
            runAsNonRoot: true
          ports:
            - name: postgres
              containerPort: 5432
              protocol: TCP
          env:
            - name: POSTGRESQL_ADMIN_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: <postgres-config-secret-name>
                  key: postgres_admin_password
            - name: POSTGRESQL_MAX_CONNECTIONS
              value: "1024"
            - name: POSTGRESQL_LOG_DESTINATION
              value: /dev/stderr
          resources:
            requests:
              cpu: 200m
              memory: 512Mi
            limits:
              cpu: "4"
              memory: 16Gi
          livenessProbe:
            exec:
              command:
                - bash
                - -c
                - pg_isready -p 5432 -d postgres
            initialDelaySeconds: 45
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            exec:
              command:
                - bash
                - -c
                - pg_isready -p 5432 -d postgres
            initialDelaySeconds: 15
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/pgsql/data
              subPath: data
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
        labels:
          app.kubernetes.io/name: postgresql-15
          app.kubernetes.io/component: database
          app.kubernetes.io/part-of: aap-external-database
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: <storage-size>
        # storageClassName: <storage-class-name>
```

Save each template to a file, replace placeholders, then apply:

```bash
oc apply -f namespace.yaml
oc apply -f secret.yaml
oc apply -f serviceaccount.yaml
oc apply -f scc-rolebinding.yaml    # OpenShift only
oc apply -f service.yaml
oc apply -f statefulset.yaml
```

### Step 1.3 — Wait for the database pod

Wait until the StatefulSet pod is `Running` and passes readiness checks.

### Step 1.4 — Verify connectivity

From inside the postgres pod, confirm PostgreSQL is accepting connections:

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  psql -U postgres -d postgres -c 'SELECT version();'
```

### Step 1.5 — Note the service hostname

AAP components need a hostname resolvable from `<aap-namespace>`. In-cluster, this is typically:

```text
<client-service-name>.<db-namespace>.svc.cluster.local
```

Use port `5432` unless you changed it.

---

## Phase 2 — OpenShift Security Context Constraints

The Red Hat PostgreSQL 15 image runs as UID/GID **26**. OpenShift's default `restricted` SCC does not allow that `fsGroup`, so the postgres pod will fail with an SCC validation error unless you grant a suitable SCC to a dedicated ServiceAccount.

Typical error when SCC is missing:

```text
unable to validate against any security context constraint:
[provider "restricted-v2": .spec.securityContext.fsGroup: Invalid value: [26]: 26 is not an allowed group, ...]
```

### Step 2.1 — Create a dedicated ServiceAccount

Do not run the postgres pod with the namespace default ServiceAccount. Create a dedicated one and reference it in the StatefulSet (`serviceAccountName`).

If you applied the ServiceAccount YAML from Phase 1, confirm it exists:

```bash
oc get serviceaccount <service-account-name> -n <db-namespace>
```

Or create it directly:

```bash
oc create serviceaccount <service-account-name> -n <db-namespace>
```

Verify the StatefulSet template sets `spec.template.spec.serviceAccountName` to the same value.

### Step 2.2 — Grant the `nonroot-v2` SCC

Bind the ServiceAccount to the `nonroot-v2` SCC. This allows the pod to run as a fixed non-root UID/GID (26) with `fsGroup: 26`.

**Option A — RoleBinding (recommended, included in Phase 1 manifests):**

```bash
oc apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: <scc-rolebinding-name>
  namespace: <db-namespace>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:openshift:scc:nonroot-v2
subjects:
  - kind: ServiceAccount
    name: <service-account-name>
    namespace: <db-namespace>
EOF
```

**Option B — `oc adm policy` (requires cluster-admin or equivalent):**

```bash
oc adm policy add-scc-to-user nonroot-v2 \
  -z <service-account-name> \
  -n <db-namespace>
```

### Step 2.3 — Verify the SCC binding

Confirm the RoleBinding exists:

```bash
oc get rolebinding <scc-rolebinding-name> -n <db-namespace>
```

Check which SCCs are available to the ServiceAccount:

```bash
oc adm policy who-can use scc/nonroot-v2 -n <db-namespace>
```

List SCCs in the cluster (optional):

```bash
oc get scc
```

### Step 2.4 — Apply the StatefulSet and confirm the pod starts

Apply the StatefulSet from Phase 1 (if not already applied):

```bash
oc apply -f statefulset.yaml
```

Watch the pod until it is ready:

```bash
oc get pod -n <db-namespace> -l app.kubernetes.io/component=database -w
```

If a previous attempt failed, delete the pod so the StatefulSet recreates it:

```bash
oc delete pod <target-postgres-pod> -n <db-namespace>
```

Wait for readiness:

```bash
oc wait --for=condition=ready pod/<target-postgres-pod> \
  -n <db-namespace> --timeout=300s
```

### Step 2.5 — Troubleshoot SCC failures

If the pod is still not scheduling, inspect events and SCC-related messages:

```bash
oc describe pod <target-postgres-pod> -n <db-namespace>
```

Look for `FailedCreate` or `unable to validate against any security context constraint` in the output.

Check pod security context settings:

```bash
oc get pod <target-postgres-pod> -n <db-namespace> \
  -o jsonpath='{.spec.serviceAccountName}{"\n"}{.spec.securityContext.fsGroup}{"\n"}'
```

**Fallback — grant `anyuid` (less restrictive, cluster-admin required):**

If `nonroot-v2` is not sufficient on your cluster, a cluster admin can grant `anyuid`:

```bash
oc adm policy add-scc-to-user anyuid \
  -z <service-account-name> \
  -n <db-namespace>
```

Then delete and recreate the pod:

```bash
oc delete pod <target-postgres-pod> -n <db-namespace>
oc wait --for=condition=ready pod/<target-postgres-pod> \
  -n <db-namespace> --timeout=300s
```

### Step 2.6 — Verify postgres is running

Once the pod is `Ready`, confirm PostgreSQL accepts connections:

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  psql -U postgres -d postgres -c 'SELECT version();'
```

Proceed to [Phase 3](#phase-3--choose-your-database-setup-path) once this succeeds.

---

## Phase 3 — Choose your database setup path

### Path A — Migrate from operator-managed postgres

Use this when AAP is already running and you want to move existing data.

**Do not** run the empty-database initialization script before restore. The restore recreates databases from the dumps.

### Path B — Fresh databases (no migration)

Use this for a new AAP install or when you do not need existing data.

1. Create one database and user per AAP component (gateway, controller, hub, EDA).
2. Enable the `hstore` extension on the hub database.
3. Create Kubernetes secrets in `<aap-namespace>` with connection details.
4. Skip to [Phase 5](#phase-5--configure-aap-to-use-the-external-database).

#### Database initialization SQL (fresh install only)

Run as the postgres superuser against the external database. Save the SQL below to a file, replace placeholders, then pipe it into the target postgres pod:

```bash
oc exec -i <target-postgres-pod> -n <db-namespace> -- \
  psql -U postgres -f - < init-databases.sql
```

```sql
CREATE USER <gateway-username> WITH PASSWORD '<gateway-password>' CREATEDB;
CREATE DATABASE <gateway-database> OWNER <gateway-username>;

CREATE USER <controller-username> WITH PASSWORD '<controller-password>' CREATEDB;
CREATE DATABASE <controller-database> OWNER <controller-username>;

CREATE USER <hub-username> WITH PASSWORD '<hub-password>' CREATEDB;
CREATE DATABASE <hub-database> OWNER <hub-username>;
\c <hub-database>
CREATE EXTENSION IF NOT EXISTS hstore;

CREATE USER <eda-username> WITH PASSWORD '<eda-password>' CREATEDB;
CREATE DATABASE <eda-database> OWNER <eda-username>;
```

---

## Phase 4 — Migrate data (Path A only)

### Step 4.1 — Scale AAP down

Stop AAP application workloads before restore so nothing writes to the database during migration.

```bash
oc patch ansibleautomationplatform <aap-cr-name> \
  -n <aap-namespace> \
  --type merge -p '{"spec":{"idle_aap":true}}'
```

Wait until component pods have stopped. Operator pods may remain running.

### Step 4.2 — Identify source databases

The operator stores connection details in secrets (one per component). Each secret typically contains `database`, `username`, and `password`.

Read credentials from a component secret:

```bash
oc get secret <source-component-secret> -n <source-namespace> \
  -o jsonpath='{.data.database}{"\n"}{.data.username}{"\n"}{.data.password}{"\n"}' \
  | while read -r key; do echo "$key" | base64 -d; echo; done
```

List databases on the source postgres pod to confirm sizes and names:

```bash
oc exec <source-postgres-pod> -n <source-namespace> -- \
  psql -U postgres -d postgres -c '\l+'
```

Ensure you have enough free disk on your workstation for the dump files copied out with `oc cp`.

### Step 4.3 — Dump source databases

For each component (gateway, controller, hub, EDA), run `pg_dump` **inside the source postgres pod** via `oc exec`, then copy the dump file to your workstation.

**1. Create the dump inside the source pod:**

```bash
oc exec <source-postgres-pod> -n <source-namespace> -- \
  env PGPASSWORD='<component-password>' pg_dump \
    -h <source-postgres-service> \
    -U <component-username> \
    -d <component-database> \
    --clean --create -Fc \
    -f /tmp/<component>.pgc
```

**2. Copy the dump to your workstation:**

```bash
oc cp <source-namespace>/<source-postgres-pod>:/tmp/<component>.pgc ./<component>.pgc
```

**3. Remove the temporary file from the pod:**

```bash
oc exec <source-postgres-pod> -n <source-namespace> -- \
  rm -f /tmp/<component>.pgc
```

**4. Verify the local dump file (optional):**

```bash
sha256sum ./<component>.pgc > ./<component>.pgc.sha256
```

Repeat for each component. You can automate this with the provided dump script, which uses the same `oc exec` and `oc cp` workflow.

### Step 4.4 — Restore into the external postgres

For each dump file, copy it into the **target** postgres pod and run `pg_restore` via `oc exec` as the postgres superuser.

**1. Copy the dump into the target pod:**

```bash
oc cp ./<component>.pgc <db-namespace>/<target-postgres-pod>:/tmp/<component>.pgc
```

**2. Drop the target database if it already exists (optional):**

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  env PGPASSWORD='<postgres-admin-password>' dropdb \
    -h <headless-service-name> \
    -U postgres \
    --if-exists \
    <component-database>
```

**3. Restore the database:**

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  env PGPASSWORD='<postgres-admin-password>' pg_restore \
    --clean --create --no-owner \
    -h <headless-service-name> \
    -U postgres \
    -d postgres \
    /tmp/<component>.pgc
```

**4. Remove the temporary file from the pod:**

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  rm -f /tmp/<component>.pgc
```

**5. Re-enable `hstore` on the hub database (if restoring hub):**

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  env PGPASSWORD='<postgres-admin-password>' psql \
    -h <headless-service-name> \
    -U postgres \
    -d <hub-database> \
    -c 'CREATE EXTENSION IF NOT EXISTS hstore;'
```

The provided restore script follows the same steps: `oc cp` → `oc exec pg_restore` → `oc exec` cleanup.

### Step 4.5 — Verify restored data

On the target postgres pod:

```bash
oc exec <target-postgres-pod> -n <db-namespace> -- \
  psql -U postgres -d postgres -c '\l+'
```

Confirm all expected databases exist and sizes look reasonable.

### Step 4.6 — Generate AAP connection secrets

Create one secret per component in `<aap-namespace>`. Each secret needs:

| Key | Value |
| --- | --- |
| `host` | Target postgres service hostname |
| `port` | `5432` |
| `database` | Same database name as before migration |
| `username` | Same username as before migration |
| `password` | Same password as before migration |
| `sslmode` | `prefer` (or per your security policy) |
| `type` | `unmanaged` |

After migration, **keep the original database names and credentials** — only the host changes.

Use the [AAP external database secrets template](#aap-external-database-secrets-template) in Phase 5, or run the provided secret-generation script to build secrets from operator-managed source secrets automatically.

---

## Phase 5 — Configure AAP to use the external database

### Step 5.1 — Apply connection secrets

Apply the per-component secrets to `<aap-namespace>`.

#### AAP external database secrets template

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: <gateway-secret-name>
  namespace: <aap-namespace>
type: Opaque
stringData:
  host: <client-service-name>.<db-namespace>.svc.cluster.local
  port: "5432"
  database: <gateway-database>
  username: <gateway-username>
  password: <gateway-password>
  type: unmanaged
---
apiVersion: v1
kind: Secret
metadata:
  name: <controller-secret-name>
  namespace: <aap-namespace>
type: Opaque
stringData:
  host: <client-service-name>.<db-namespace>.svc.cluster.local
  port: "5432"
  database: <controller-database>
  username: <controller-username>
  password: <controller-password>
  sslmode: prefer
  type: unmanaged
---
apiVersion: v1
kind: Secret
metadata:
  name: <hub-secret-name>
  namespace: <aap-namespace>
type: Opaque
stringData:
  host: <client-service-name>.<db-namespace>.svc.cluster.local
  port: "5432"
  database: <hub-database>
  username: <hub-username>
  password: <hub-password>
  sslmode: prefer
  type: unmanaged
---
apiVersion: v1
kind: Secret
metadata:
  name: <eda-secret-name>
  namespace: <aap-namespace>
type: Opaque
stringData:
  host: <client-service-name>.<db-namespace>.svc.cluster.local
  port: "5432"
  database: <eda-database>
  username: <eda-username>
  password: <eda-password>
  sslmode: prefer
  type: unmanaged
```

### Step 5.2 — Update the AnsibleAutomationPlatform CR

Reference the secrets on the custom resource. At minimum, set:

| Component | CR field |
| --- | --- |
| Platform gateway | `spec.database.database_secret` |
| Automation controller | `spec.controller.postgres_configuration_secret` |
| Automation hub | `spec.hub.postgres_configuration_secret` |
| Event-Driven Ansible | `spec.eda.database.database_secret` |

#### AnsibleAutomationPlatform CR template

```yaml
apiVersion: aap.ansible.com/v1alpha1
kind: AnsibleAutomationPlatform
metadata:
  name: <aap-cr-name>
  namespace: <aap-namespace>
spec:
  database:
    database_secret: <gateway-secret-name>
  controller:
    postgres_configuration_secret: <controller-secret-name>
  hub:
    postgres_configuration_secret: <hub-secret-name>
  eda:
    database:
      database_secret: <eda-secret-name>
```

Refer to the [AAP 2.6 external database documentation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/install-configure_an_external_database_for_ansible_automation_platform) for complete CR examples.

### Step 5.3 — Disable operator-managed postgres

Once AAP is configured for external databases, the operator should no longer be your source of truth for postgres. Do not delete the old StatefulSet until you have verified the migration.

---

## Phase 6 — Cutover and validation

### Step 6.1 — Scale AAP back up

```bash
oc patch ansibleautomationplatform <aap-cr-name> \
  -n <aap-namespace> \
  --type merge -p '{"spec":{"idle_aap":false}}'
```

### Step 6.2 — Watch pod startup

Monitor gateway, controller, hub, and EDA pods. Check for database connection errors in logs.

### Step 6.3 — Functional checks

- [ ] Platform gateway UI loads and login works
- [ ] Automation controller lists jobs, templates, and inventories
- [ ] Automation hub serves collections
- [ ] EDA activates rules (if enabled)
- [ ] Run a simple job end-to-end

### Step 6.4 — Decommission old postgres (optional)

Only after successful validation:

1. Confirm AAP no longer references the operator-managed postgres.
2. Take a final backup of the old instance if required by your retention policy.
3. Scale down or remove the old postgres StatefulSet.

---

## Troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Pod forbidden by SCC | OpenShift SCC mismatch | Grant `nonroot-v2` or `anyuid` to the database ServiceAccount |
| `ImagePullBackOff` | Missing registry access | Configure pull secret for `registry.redhat.io` |
| AAP cannot connect | Wrong host or secret | From an AAP pod: `oc exec <aap-pod> -n <aap-namespace> -- nc -zv <client-service-name>.<db-namespace>.svc.cluster.local 5432` |
| Hub migration fails | Missing `hstore` | `CREATE EXTENSION hstore;` on hub database |
| Restore errors on existing DB | Conflicting objects | Drop target database first, then restore |
| Password issues during install | Special characters | AAP passwords must not contain `'`, `"`, or `\` |

---

## Checklist summary

**Deploy external postgres**

- [ ] Manifests applied
- [ ] Pod running and ready
- [ ] SCC configured (OpenShift)
- [ ] Service hostname documented

**Migrate (if applicable)**

- [ ] AAP scaled down
- [ ] Dumps created and verified
- [ ] Restored to external postgres
- [ ] Connection secrets created in AAP namespace

**Cutover**

- [ ] AnsibleAutomationPlatform CR updated
- [ ] AAP scaled up
- [ ] All components validated
- [ ] Old postgres decommissioned (optional)
