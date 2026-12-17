# cnpg-cluster

![Version: 2.4.2](https://img.shields.io/badge/Version-2.4.2-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.29.0](https://img.shields.io/badge/AppVersion-1.29.0-informational?style=flat-square)

DEPRECATED - use the official CloudNativePG cluster chart. A Helm Chart to deploy easily a CNPG cluster

> [!WARNING]
> **This chart is deprecated.** The official [`cluster` chart](https://github.com/cloudnative-pg/charts/tree/main/charts/cluster) of CloudNativePG ([Artifact Hub](https://artifacthub.io/packages/helm/cloudnative-pg/cluster)) replaces it. The versions already published stay available.

## Migrating to the official chart

Moving a release to the `cluster` chart is a `helm upgrade` of the same release, as long as the `Cluster` keeps its name: otherwise Helm deletes it and creates another one. The official chart names it `<release>-cluster`, so set `fullnameOverride` to the name you have today (`kubectl get clusters.postgresql.cnpg.io`), or alias the dependency when the cluster is part of a larger chart.

| This chart | `cluster` chart |
| ---------- | --------------- |
| `dbName`, `credentials.username` | `cluster.initdb.database`, `cluster.initdb.owner` |
| `credentials.existingSecrets.app.secretName` | `cluster.initdb.secret.name` |
| `credentials.existingSecrets.postgres.secretName`, `enableSuperuserAccess` | `cluster.superuserSecret`, `cluster.enableSuperuserAccess` |
| `instances`, `imageName`, `resources`, `affinity` | the same keys under `cluster:` |
| `storageClass`, `pvcSize.data`, `pvcSize.wal` | `cluster.storage.{storageClass,size}`, `cluster.walStorage.{enabled,storageClass,size}` |
| `parameters`, `pgHba` | `cluster.postgresql.parameters`, `cluster.postgresql.pg_hba` |
| `monitoring.enabled` | `cluster.monitoring.enabled` |
| `backup.*` | `backups.*` |
| `pooler` | `poolers`, a list |
| `infosSecret` | none: the operator's `<cluster>-app` secret holds the host, port, database, user, password and URI |
| `extraObjects` | none: put the objects in the chart that installs the cluster |

[template-monorepo-ts#5](https://github.com/this-is-tobi/template-monorepo-ts/pull/5) is a worked example.

## Installing the Chart

### CLI

**Using Traditional Helm Repository:**
```sh
helm repo add tobi https://this-is-tobi.github.io/helm-charts
helm repo update
helm install <release_name> tobi/cnpg-cluster
```

**Using OCI Registry (Recommended):**
```sh
helm install <release_name> oci://ghcr.io/this-is-tobi/charts/cnpg-cluster --version 2.4.2
```

### ArgoCD

**Using Helm Repository:**
```yaml
[...]
sources:
- repoURL: https://this-is-tobi.github.io/helm-charts
  chart: cnpg-cluster
  targetRevision: 2.4.2
  helm:
    releaseName: <release_name>
    parameters: []
    values: ""
```

**Using OCI Registry:**
```yaml
[...]
sources:
- repoURL: ghcr.io/this-is-tobi/charts
  chart: cnpg-cluster
  targetRevision: 2.4.2
  helm:
    releaseName: <release_name>
    parameters: []
    values: ""
```

### Helm dependency

**Using Helm Repository:**
```yaml
# Chart.yaml
[...]
dependencies:
- name: cnpg-cluster
  version: 2.4.2
  repository: https://this-is-tobi.github.io/helm-charts
  condition: cnpg-cluster.enabled
```

**Using OCI Registry:**
```yaml
# Chart.yaml
[...]
dependencies:
- name: cnpg-cluster
  version: 2.4.2
  repository: oci://ghcr.io/this-is-tobi/charts
  condition: cnpg-cluster.enabled
```

`values.yaml`:

```yaml
[...]
cnpg-cluster:
  enabled: true
```

## Quick Start

### Basic Deployment (Operator-Managed Credentials - Recommended)

Deploy a basic 3-instance PostgreSQL cluster. The CNPG operator auto-generates secure, stable passwords:

```bash
# Deploy cluster (passwords managed by the operator, stable across helm upgrades)
helm install my-postgres oci://ghcr.io/this-is-tobi/charts/cnpg-cluster

# Retrieve the generated application password
kubectl get secret my-postgres-cnpg-cluster-app -o jsonpath='{.data.password}' | base64 -d
```

This creates:
- A 3-instance PostgreSQL cluster with automatic failover
- Operator-managed secure passwords (stable across `helm upgrade` and ArgoCD syncs)
- An application user and database named after the release
- Services for read-write (`my-postgres-cnpg-cluster-rw`) and read-only (`my-postgres-cnpg-cluster-ro`) connections

### Using Kubernetes Secrets (Production Recommended)

For production, manage credentials externally using Kubernetes Secrets:

```bash
# Create secret with your credentials
kubectl create secret generic postgres-app-credentials \
  --from-literal=username=myapp \
  --from-literal=password="$(openssl rand -base64 32)" \
  --type=kubernetes.io/basic-auth

kubectl create secret generic postgres-admin-credentials \
  --from-literal=username=postgres \
  --from-literal=password="$(openssl rand -base64 32)" \
  --type=kubernetes.io/basic-auth

# Deploy using existing secrets
helm install my-postgres oci://ghcr.io/this-is-tobi/charts/cnpg-cluster \
  --set credentials.username=myapp \
  --set credentials.existingSecrets.enabled=true \
  --set credentials.existingSecrets.app.secretName=postgres-app-credentials \
  --set credentials.existingSecrets.postgres.secretName=postgres-admin-credentials
```

### Minimal values.yaml

```yaml
# Minimal configuration with operator-managed passwords (recommended)
dbName: myapp
credentials:
  username: myapp_user
  # password and postgresPassword managed by the CNPG operator
```

## Credentials Management

The chart supports three credential management modes, **auto-detected** from the values you provide:

### 1. Operator-managed (default — recommended)

When `credentials.password`, `credentials.postgresPassword`, and `credentials.existingSecrets.enabled` are all left empty/false, the chart does **not** create any credential secrets. Instead, the CNPG operator auto-generates `<cluster>-app` and `<cluster>-superuser` secrets with secure random passwords.

**Why this is recommended:**
- Passwords are **stable across `helm upgrade`** and ArgoCD syncs — no rotation unless you explicitly trigger it.
- Works seamlessly with GitOps tools (ArgoCD, Flux) that use `helm template` without cluster access.
- No secrets in your values files or Git history.

```yaml
credentials:
  username: myapp
  # password: ""           — leave empty (default)
  # postgresPassword: ""   — leave empty (default)
```

To retrieve the generated password:
```bash
kubectl get secret <release>-<chart>-app -o jsonpath='{.data.password}' | base64 -d
```

### 2. Chart-managed (explicit passwords)

When you set `credentials.password` and/or `credentials.postgresPassword`, the chart creates `<cluster>-admin` and `<cluster>-app` secrets. This also enables the `infosSecret` feature (connection string secret).

For any password not explicitly set, the chart uses Helm's `lookup` function to read the existing secret from the cluster — preserving the password across `helm upgrade`. If the secret doesn't exist yet (first install), a random 24-character password is generated.

> **⚠️ GitOps warning (ArgoCD, Flux):** These tools render templates without cluster access, so `lookup` always returns empty. If you use chart-managed mode with a GitOps tool, you **must** set both `credentials.password` and `credentials.postgresPassword` explicitly — otherwise a new random password will be generated on every sync.

```yaml
credentials:
  username: myapp
  password: "my-known-password"
  postgresPassword: "my-admin-password"

infosSecret:
  create: true  # Only works in chart-managed mode
```

### 3. External secrets (pre-existing)

When `credentials.existingSecrets.enabled: true`, the chart references your pre-created Kubernetes secrets. Use this with External Secrets Operator, Vault, Sealed Secrets, or manual `kubectl create secret`.

```yaml
credentials:
  username: myapp
  existingSecrets:
    enabled: true
    app:
      secretName: "my-app-credentials"       # type: kubernetes.io/basic-auth
    postgres:
      secretName: "my-admin-credentials"     # type: kubernetes.io/basic-auth
```

### Mode comparison

| Feature | Operator-managed | Chart-managed | External |
|---------|:---:|:---:|:---:|
| Passwords stable on upgrade | ✅ | ✅ (`lookup` or explicit) | ✅ |
| ArgoCD/GitOps compatible | ✅ | ⚠️ (set both passwords explicitly) | ✅ |
| No secrets in values/Git | ✅ | ❌ | ✅ |
| `infosSecret` support | ❌ | ✅ | ❌ |
| Requires pre-created secrets | ❌ | ❌ | ✅ |

## Configuration Examples

> **Avoid embedding passwords, API keys, or credentials directly in values.yaml files or Helm commands.**  
> Always use one of these secure methods:
> - **Operator-managed passwords** (default, recommended): Leave credentials empty — the CNPG operator generates stable secrets automatically
> - **Kubernetes Secrets** (production): Use `credentials.existingSecrets.enabled=true` with pre-created secrets
> - **External secret managers**: Integrate with Vault, AWS Secrets Manager, or External Secrets Operator

### Production Setup

High-availability cluster with backups, monitoring, and proper secret management:

```yaml
instances: 3

# Use existing secrets (RECOMMENDED for production)
credentials:
  username: myapp
  existingSecrets:
    enabled: true
    app:
      secretName: "postgres-app-secret"
    postgres:
      secretName: "postgres-admin-secret"

# Backups
backup:
  enabled: true
  destinationPath: "s3://my-bucket/postgres-backups"
  endpointURL: "https://s3.amazonaws.com"
  s3Credentials:
    create: false
    secretName: "s3-backup-credentials"
  retentionPolicy: "30d"

# Monitoring
monitoring:
  enabled: true

# HA configuration
affinity:
  topologyKey: topology.kubernetes.io/zone
```

**Create secrets:**
```bash
kubectl create secret generic postgres-app-secret \
  --from-literal=username=myapp \
  --from-literal=password="$(openssl rand -base64 32)" \
  --type=kubernetes.io/basic-auth

kubectl create secret generic postgres-admin-secret \
  --from-literal=username=postgres \
  --from-literal=password="$(openssl rand -base64 32)" \
  --type=kubernetes.io/basic-auth

kubectl create secret generic s3-backup-credentials \
  --from-literal=accessKeyId="YOUR_KEY" \
  --from-literal=secretAccessKey="YOUR_SECRET"
```

### Development Setup

Minimal resources with auto-generated passwords:

```yaml
instances: 1

credentials:
  username: dev_user
  # Passwords managed by the operator

pvcSize:
  data: "5Gi"
  wal: null

resources:
  requests:
    memory: "512Mi"
    cpu: "250m"

enableSuperuserAccess: false
```

### Recovery from Backup

```yaml
mode: "recovery"
instances: 3

credentials:
  username: app_user
  existingSecrets:
    enabled: true
    app:
      secretName: "postgres-app-secret"
    postgres:
      secretName: "postgres-admin-secret"

recovery:
  destinationPath: "s3://my-bucket/postgres-backups"
  endpointURL: "https://s3.amazonaws.com"
  clusterName: "my-postgres"
  s3Credentials:
    create: false
    secretName: "s3-backup-credentials"
  # Optional: point-in-time recovery
  extraArgs:
    recoveryTarget:
      targetTime: "2024-11-24 14:30:00+00"
```

For more advanced scenarios (replicas, connection pooling, custom parameters, etc.), refer to the [values documentation](#values) below.

## Common Use Cases

### 1. Application Database

Create a database and auto-inject connection details into your app.

**Using operator-managed credentials** (recommended — use the operator-generated `<cluster>-app` secret directly):

```yaml
instances: 3
dbName: myapp_production

credentials:
  username: myapp
  # password managed by the operator

backup:
  enabled: true
  destinationPath: "s3://backups/myapp-prod"
  retentionPolicy: "30d"
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      containers:
      - name: app
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: <release>-cnpg-cluster-app  # Operator-generated secret
              key: password
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: <release>-cnpg-cluster-app
              key: username
```

**Using chart-managed credentials with `infosSecret`** (requires explicit password):

```yaml
instances: 3
dbName: myapp_production

credentials:
  username: myapp
  password: "my-explicit-password"
  postgresPassword: "my-admin-password"

infosSecret:
  create: true
  secretName: "myapp-db-connection"  # Provides DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASS, DB_URL

backup:
  enabled: true
  destinationPath: "s3://backups/myapp-prod"
  retentionPolicy: "30d"
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  template:
    spec:
      containers:
      - name: app
        envFrom:
        - secretRef:
            name: myapp-db-connection
```

### 2. Multi-Database Cluster

Create multiple databases in one cluster using initialization SQL:

```yaml
instances: 3
credentials:
  username: app_user
  # password auto-generated

initDb:
  extraArgs:
    postInitApplicationSQL:
    - "CREATE DATABASE analytics OWNER app_user;"
    - "CREATE DATABASE reporting OWNER app_user;"
```

For advanced scenarios (external replicas, connection pooling, custom PostgreSQL parameters, major version upgrades, etc.), refer to the [values documentation](#values) below.

## Features

### Database Connection Info Secret

The chart can automatically create a Kubernetes Secret containing all necessary database connection information. This is useful for:
- Application deployments that need database credentials
- Backup tools like `backup-utils`
- Monitoring and maintenance scripts

> **Note:** `infosSecret` requires chart-managed credentials (explicit `credentials.password`). When using operator-managed or external credentials, reference the operator-generated `<cluster>-app` secret directly.

**Enable the feature:**

```yaml
infosSecret:
  create: true
  secretName: "my-db-connection"  # Optional, defaults to <release-name>-infos
```

**Generated secret contains (keys are configurable):**

| Key | Description | Example | Configurable via |
|-----|-------------|---------|------------------|
| `DB_HOST` | PostgreSQL read-write service hostname | `my-postgres-rw.default.svc` | `infosSecret.keys.host` |
| `DB_PORT` | PostgreSQL port | `5432` | `infosSecret.keys.port` |
| `DB_NAME` | Database name | `myapp` | `infosSecret.keys.name` |
| `DB_USER` | Application username | `myapp_user` | `infosSecret.keys.user` |
| `DB_PASS` | Application password | `generated-password` | `infosSecret.keys.password` |
| `DB_URL` | Full connection string | `postgresql://user:pass@host:5432/db` | `infosSecret.keys.url` |

**Add query parameters to connection URL:**

```yaml
infosSecret:
  create: true
  urlParameters: "sslmode=require&connect_timeout=10&application_name=myapp"
  # Generates: postgresql://user:pass@host:5432/db?sslmode=require&connect_timeout=10&application_name=myapp
```

Common parameters:
- `sslmode` - SSL/TLS mode (`disable`, `require`, `verify-ca`, `verify-full`)
- `connect_timeout` - Connection timeout in seconds
- `application_name` - Application identifier for monitoring
- `options` - PostgreSQL runtime parameters (e.g., `options=-c%20search_path=myschema`)

**Customize environment variable names:**

```yaml
infosSecret:
  create: true
  keys:
    host: "POSTGRES_HOST"             # Instead of DB_HOST
    port: "POSTGRES_PORT"             # Instead of DB_PORT
    name: "POSTGRES_DB"               # Instead of DB_NAME
    user: "POSTGRES_USER"             # Instead of DB_USER
    password: "POSTGRES_PASSWORD"     # Instead of DB_PASS
    url: "DATABASE_URL"               # Instead of DB_URL
```

**Usage example with backup-utils:**

```yaml
# PostgreSQL database
cnpg-cluster:
  enabled: true
  dbName: production
  credentials:
    username: app_user
  infosSecret:
    create: true
    secretName: postgres-connection

# Automated backups
backup-utils:
  enabled: true
  backups:
    postgresBackup:
      enabled: true
      type: postgres
      job:
        schedule: "0 2 * * *"
      envFrom:
        - secretRef:
            name: postgres-connection  # Reference the infos secret
      secrets:
        S3_ENDPOINT: "https://s3.amazonaws.com"
        S3_ACCESS_KEY: "AKIAIOSFODNN7EXAMPLE"
        S3_SECRET_KEY: "secret"
        S3_BUCKET_NAME: "backups"
```

## Values

### Affinity

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{"topologyKey":"topology.kubernetes.io/zone"}` | Affinity rules for the database pods. |
| topologySpreadConstraints | list | `[]` | Topology spread constraints for the database pods. |

### Backup

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| backup.compression | string | `""` | Which compression algorithm should be used for cnpg backups (should be one of "gzip", "bzip2" or "snappy"), leave blank to disable compression. |
| backup.cron | string | `"0 0 */6 * * *"` | The cron rule used for cnpg backups. By default it runs every 6 hours. |
| backup.dataAdditionalCommandArgs | list | `[]` | Additional command line arguments passed to `barman-cloud-backup` (e.g. `["--min-chunk-size=100MB"]` to stay under the S3 limit of 1000 multipart upload chunks on large backups). |
| backup.destinationPath | string | `""` | S3 destination path for cnpg backups (it should be set like `s3://<bucket_name>/<path>`). |
| backup.enabled | bool | `false` | Whether or not cnpg cluster backup should be enabled. |
| backup.encryption | string | `""` | Encryption algorithm for backups (e.g., AES256). Leave blank to disable encryption. |
| backup.endpointCA.create | bool | `false` | Whether or not to create S3 CA kubernetes secret used for cnpg backups. It will use `secretName`, `endpointCA.key` and `endpointCA.value` to create the secret. |
| backup.endpointCA.key | string | `"ca.crt"` | The secret key containing S3 CA for cnpg backups. |
| backup.endpointCA.secretName | string | `""` | The secret name containing S3 CA for cnpg backups, leave it empty to auto-generate the secret name. |
| backup.endpointCA.value | string | `""` | The S3 certificate used for cnpg backups. Only needed if `backup.endpointCA.create` is set to `true`. |
| backup.endpointURL | string | `""` | S3 endpoint for cnpg backups. |
| backup.extraConfiguration | object | `{}` | Extra fields deep-merged into the barman object store configuration (plugin ObjectStore `spec.configuration` or legacy in-tree `barmanObjectStore`) for fields not explicitly exposed by this chart (e.g. `tags`, `historyTags`, `data.immediateCheckpoint`, `wal.restoreAdditionalCommandArgs`, `azureCredentials`). Provided fields take precedence over chart-rendered ones; lists are replaced, not merged (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BarmanObjectStoreConfiguration). |
| backup.extraSpec | object | `{}` | Extra spec fields merged into the ObjectStore CR (e.g. `serverName`, `tags`, `historyTags`, `instanceSidecarConfiguration`) for fields not explicitly exposed by this chart. Only used when `backup.legacyMode` is set to `false` (See. https://cloudnative-pg.io/plugin-barman-cloud/docs/plugin-barman-cloud.v1/#objectstorespec). |
| backup.jobs | int | `1` | Number of parallel backup jobs. |
| backup.legacyMode | bool | `false` | Use legacy in-tree backup method instead of barman-cloud plugin (deprecated, will be removed in future CNPG versions). When `false` (recommended), uses the official barman-cloud plugin with ObjectStore CRD. When `true`, falls back to the deprecated in-tree barmanObjectStore configuration. |
| backup.maxParallel | int | `1` | Maximum parallel WAL processing during backup. |
| backup.pluginExtraParameters | object | `{}` | Extra parameters to pass to the barman-cloud backup plugin (e.g. `serverName` to isolate WAL paths when reusing the same S3 bucket after a recovery). Only used when `backup.legacyMode` is set to `false`. |
| backup.retentionPolicy | string | `"14d"` | Retention policy for cnpg backups recurrences. |
| backup.s3Credentials.accessKeyId.key | string | `"accessKeyId"` | S3 accessKeyId kubernetes secret key used for cnpg backups. |
| backup.s3Credentials.accessKeyId.value | string | `""` | S3 accessKeyId value used for cnpg backups. Only needed if `backup.s3Credentials.create` is set to `true`. |
| backup.s3Credentials.create | bool | `false` | Whether or not to create S3 credentials kubernetes secret used for cnpg backups. It will use `secretName`, `accessKeyId.key`, `accessKeyId.value`, `secretAccessKey.key` and `secretAccessKey.value` to create the secret. |
| backup.s3Credentials.region.key | string | `"region"` | S3 region kubernetes secret key used for cnpg backups. |
| backup.s3Credentials.region.value | string | `"us-east1"` | S3 region value used for cnpg backups. Only needed if `backup.s3Credentials.create` is set to `true`. |
| backup.s3Credentials.secretAccessKey.key | string | `"secretAccessKey"` | S3 secretAccessKey kubernetes secret key used for cnpg backups. |
| backup.s3Credentials.secretAccessKey.value | string | `""` | S3 secretAccessKey value used for cnpg backups. Only needed if `backup.s3Credentials.create` is set to `true`. |
| backup.s3Credentials.secretName | string | `""` | S3 kubernetes secret name used for cnpg backups, leave it empty to auto-generate the secret name. |
| backup.walAdditionalCommandArgs | list | `[]` | Additional command line arguments passed to `barman-cloud-wal-archive` (e.g. `["--read-timeout=60"]`). |

### Database

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| credentials.existingSecrets.app.secretName | string | `""` | Name of the kubernetes secret to retrieve app user auth infos. Secret should be of type `kubernetes.io/basic-auth` with `username` and `password` keys. |
| credentials.existingSecrets.enabled | bool | `false` | Enable the load of the following secrets to bootstrap the database, instead of generating them with the previous values. |
| credentials.existingSecrets.postgres.secretName | string | `""` | Name of the kubernetes secret to retrieve postgres superuser auth infos. Secret should be of type `kubernetes.io/basic-auth` with `username` and `password` keys. |
| credentials.password | string | `""` | Password of the database user. When empty and `existingSecrets.enabled` is `false`, the CNPG operator auto-generates a stable secret (recommended). In chart-managed mode (when at least one password is set), empty passwords are resolved via `lookup` to reuse existing secrets — but `lookup` does not work with ArgoCD/GitOps, so set both passwords explicitly in that case. |
| credentials.postgresPassword | string | `""` | Password of the postgres superuser. Same behavior as `credentials.password` — leave empty to let the CNPG operator manage it, or set explicitly for chart-managed mode. |
| credentials.username | string | `""` | Username of the database user (it is used for the database owner - needed also if `credentials.existingSecrets.enabled` is set to `true`). |
| dbName | string | `""` | Name of the database (Default is `fullnameOverride` > `nameOverride` > name of the Helm release). |
| enableSuperuserAccess | bool | `true` | Enable superuser access. |
| exposed | bool | `false` | Whether or not a NodePort service should be created to exposed the database. |
| extraSpec | object | `{}` | Additional specifications to add to the cnpg cluster manifest (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-Cluster). This allows you to replace any default configuration of the chart and add new configurations that are not yet supported (for example, when a new version of the CNPG is released with new features that are not yet supported). |
| imageName | string | `""` | Name of the image used for database.  By default (empty string), the operator will install the latest available minor version of the latest major version of PostgreSQL when the operator was released |
| imagePullPolicy | string | `"IfNotPresent"` | Pull policy for the database image. |
| infosSecret.create | bool | `false` | Whether or not to create an infos secret containing database connection information (host, port, database name, username, password, and connection string). Only effective when `credentials.password` is set (chart-managed credentials). When credentials are operator-managed, use the operator-generated `<cluster>-app` secret directly. |
| infosSecret.keys.host | string | `"DB_HOST"` | Key for database host. |
| infosSecret.keys.name | string | `"DB_NAME"` | Key for database name. |
| infosSecret.keys.password | string | `"DB_PASS"` | Key for database password. |
| infosSecret.keys.port | string | `"DB_PORT"` | Key for database port. |
| infosSecret.keys.url | string | `"DB_URL"` | Key for database connection string. |
| infosSecret.keys.user | string | `"DB_USER"` | Key for database username. |
| infosSecret.secretName | string | `""` | Name of the secret to create (defaults to `<fullname>-infos`). |
| infosSecret.urlParameters | string | `""` | Query parameters to append to the connection URL (e.g., sslmode, connect_timeout, application_name). Leave empty for no parameters. |
| initDb.extraArgs | object | `{}` | Extra configuration of the initDb bootstrap process (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BootstrapInitDB). |
| instances | int | `3` | Number of instances to spawn in the cluster. |
| logLevel | string | `"info"` | Log level used by the operator (one of `error`, `warning`, `info` (default), `debug`, `trace`). |
| mode | string | `"primary"` | Mode used to deploy the cnpg cluster, it should be `primary`, `replica` or `recovery`. |
| nodePort | int | `30000` | Port used for NodePort service. Needs `exposed` tu be true. |
| parameters | object | `{}` | Customize Postgresql parameters. |
| pgHba | list | `[]` | Client authentication entries for pg_hba.conf file (See. https://www.postgresql.org/docs/current/auth-pg-hba-conf.html). |
| primaryUpdateStrategy | string | `"unsupervised"` | Rolling update strategy used. `unsupervised` for automated update of the primary once all replicas have been upgraded (default). `supervised` for manual supervision to perform the switchover of the primary. |

### Databases

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| databases | list | `[]` | Declarative management of databases inside the cnpg cluster. Each entry creates a separate Database CRD (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-Database). Note that Database CRDs are NOT created in replica mode (CNPG limitation) and that reserved database names (postgres, template0, template1) cannot be used. |

### Image pull secret

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| imageCredentials.email | string | `""` | Email to pull images. |
| imageCredentials.password | string | `""` | Password to pull images. |
| imageCredentials.registry | string | `""` | Registry to pull images from. |
| imageCredentials.username | string | `""` | Username to pull images. |

### Monitoring

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| monitoring.enabled | bool | `false` | Specifies whether the monitoring should be enabled. Requires Prometheus Operator CRDs. |
| monitoring.podMonitor.additionalLabels | object | `{}` | Additional labels for the podMonitor |
| monitoring.podMonitor.extraMatchLabels | object | `{}` | Additional match labels for the podMonitor |
| monitoring.podMonitor.metricRelabelings | list | `[]` | Metrics relabel configurations to apply to samples before ingestion. |
| monitoring.podMonitor.relabelings | list | `[]` | Relabel configurations to apply to samples before scraping. |

### Pooler

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| pooler.enabled | bool | `false` | Whether or not Pgbouncer should be enabled. |
| pooler.instances | int | `3` | The number of replicas we want  |
| pooler.pgbouncer | object | `{}` | The PgBouncer configuration (see. https://www.pgbouncer.org/config.html). |
| pooler.template | object | `{}` | The template of the Pod to be created (see. https://cloudnative-pg.io/documentation/current/connection_pooling/#pod-templates). |
| pooler.type | string | `"rw"` | Which instances we must forward traffic to. |

### Resources

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| pvcSize.data | string | `"2Gi"` | Size of the data PVC used by each cnpg instance. |
| pvcSize.wal | string | `"1Gi"` | Size of the WAL PVC used by each cnpg instance (if value is `null` then WAL files are stored within the data PVC). |
| resources.limits.cpu | string | `"500m"` | CPU limit for the database instance. |
| resources.limits.memory | string | `"1Gi"` | Memory limit for the database instance. |
| resources.requests.cpu | string | `"250m"` | CPU request for the database instance. |
| resources.requests.memory | string | `"512Mi"` | Memory request for the database instance. |
| storageClass | string | `""` | Storage class used for data and WAL PVCs. Leave empty to use the default storage class of the cluster. |

### Recovery mode

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| recovery.clusterName | string | `""` | Primary cnpg cluster name used for recovery mode. |
| recovery.destinationPath | string | `""` | S3 destination path used for recovery mode (it should be set like `s3://<bucket_name>/<path>`). |
| recovery.endpointCA.create | bool | `false` | Whether or not to create S3 CA kubernetes secret used for recovery mode. It will use `secretName`, `endpointCA.key` and `endpointCA.value` to create the secret. |
| recovery.endpointCA.key | string | `"ca.crt"` | The secret key containing S3 CA used for recovery mode. |
| recovery.endpointCA.secretName | string | `""` | The secret name containing S3 CA used for recovery mode, leave it empty to auto-generate the secret name. |
| recovery.endpointCA.value | string | `""` | The S3 certificate used for recovery mode. Only needed if `recovery.endpointCA.create` is set to `true`. |
| recovery.endpointURL | string | `""` | S3 endpoint used for recovery mode. |
| recovery.extraArgs | object | `{}` | Extra configuration of the initDb bootstrap process (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BootstrapInitDB). |
| recovery.extraConfiguration | object | `{}` | Extra fields deep-merged into the recovery barman object store configuration (plugin ObjectStore `spec.configuration` or legacy in-tree `barmanObjectStore`) for fields not explicitly exposed by this chart (e.g. `wal.maxParallel`, `wal.restoreAdditionalCommandArgs`). Provided fields take precedence over chart-rendered ones; lists are replaced, not merged (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BarmanObjectStoreConfiguration). |
| recovery.extraSpec | object | `{}` | Extra spec fields merged into the recovery ObjectStore CR (e.g. `serverName`, `tags`, `historyTags`, `instanceSidecarConfiguration`). Only used when `backup.legacyMode` is set to `false` (See. https://cloudnative-pg.io/plugin-barman-cloud/docs/plugin-barman-cloud.v1/#objectstorespec). |
| recovery.maxParallelWal | int | `8` | The number of parallel process that will be applied when applying wals. |
| recovery.s3Credentials.accessKeyId.key | string | `"accessKeyId"` | S3 accessKeyId kubernetes secret key used for recovery mode. |
| recovery.s3Credentials.accessKeyId.value | string | `""` | S3 accessKeyId value used for recovery mode. Only needed if `recovery.s3Credentials.create` is set to `true`. |
| recovery.s3Credentials.create | bool | `false` | Whether or not to create S3 credentials kubernetes secret used for recovery mode. It will use `secretName`, `accessKeyId.key`, `accessKeyId.value`, `secretAccessKey.key` and `secretAccessKey.value` to create the secret. |
| recovery.s3Credentials.region.key | string | `"region"` | S3 region kubernetes secret key used for recovery mode. |
| recovery.s3Credentials.region.value | string | `"us-east1"` | S3 region value used for recovery mode. Only needed if `recovery.s3Credentials.create` is set to `true`. |
| recovery.s3Credentials.secretAccessKey.key | string | `"secretAccessKey"` | S3 secretAccessKey kubernetes secret key used for recovery mode. |
| recovery.s3Credentials.secretAccessKey.value | string | `""` | S3 secretAccessKey value used for recovery mode. Only needed if `recovery.s3Credentials.create` is set to `true`. |
| recovery.s3Credentials.secretName | string | `""` | S3 kubernetes secret name used for recovery mode, leave it empty to auto-generate the secret name. |

### Replica mode

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| replica.clusterName | string | `""` | Primary cnpg cluster name used for replica mode. |
| replica.dbName | string | `""` | Primary database name used for replica mode. |
| replica.destinationPath | string | `""` | S3 destination path used for replica mode (it should be set like `s3://<bucket_name>/<path>`). |
| replica.endpointCA.create | bool | `false` | Whether or not to create S3 CA kubernetes secret used for replica mode. It will use `secretName`, `endpointCA.key` and `endpointCA.value` to create the secret. |
| replica.endpointCA.key | string | `"ca.crt"` | The secret key containing S3 CA used for replica mode. |
| replica.endpointCA.secretName | string | `""` | The secret name containing S3 CA used for replica mode, leave it empty to auto-generate the secret name. |
| replica.endpointCA.value | string | `""` | The S3 certificate used for replica mode. Only needed if `replica.endpointCA.create` is set to `true`. |
| replica.endpointURL | string | `""` | S3 endpoint used for replica mode. |
| replica.extraArgs | object | `{}` | Extra configuration of the initDb bootstrap process (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BootstrapInitDB). |
| replica.extraConfiguration | object | `{}` | Extra fields deep-merged into the replica barman object store configuration (plugin ObjectStore `spec.configuration` or legacy in-tree `barmanObjectStore`) for fields not explicitly exposed by this chart (e.g. `wal.maxParallel`, `wal.restoreAdditionalCommandArgs`). Provided fields take precedence over chart-rendered ones; lists are replaced, not merged (See. https://cloudnative-pg.io/documentation/current/cloudnative-pg.v1/#postgresql-cnpg-io-v1-BarmanObjectStoreConfiguration). |
| replica.extraSpec | object | `{}` | Extra spec fields merged into the replica ObjectStore CR (e.g. `serverName`, `tags`, `historyTags`, `instanceSidecarConfiguration`). Only used when `backup.legacyMode` is set to `false` (See. https://cloudnative-pg.io/plugin-barman-cloud/docs/plugin-barman-cloud.v1/#objectstorespec). |
| replica.host | string | `""` | Primary cnpg cluster host used for replica mode. |
| replica.maxParallelWal | int | `8` | The number of parallel process that will be applied when applying wals. |
| replica.port | int | `5432` | Primary cnpg cluster port used for replica mode. |
| replica.s3Credentials.accessKeyId.key | string | `"accessKeyId"` | S3 accessKeyId kubernetes secret key used for replica mode. |
| replica.s3Credentials.accessKeyId.value | string | `""` | S3 accessKeyId value used for replica mode. Only needed if `replica.s3Credentials.create` is set to `true`. |
| replica.s3Credentials.create | bool | `false` | Whether or not to create S3 credentials kubernetes secret used for replica mode. It will use `secretName`, `accessKeyId.key`, `accessKeyId.value`, `secretAccessKey.key` and `secretAccessKey.value` to create the secret. |
| replica.s3Credentials.region.key | string | `"region"` | S3 region kubernetes secret key used for replica mode. |
| replica.s3Credentials.region.value | string | `"us-east1"` | S3 region value used for replica mode. Only needed if `replica.s3Credentials.create` is set to `true`. |
| replica.s3Credentials.secretAccessKey.key | string | `"secretAccessKey"` | S3 secretAccessKey kubernetes secret key used for replica mode. |
| replica.s3Credentials.secretAccessKey.value | string | `""` | S3 secretAccessKey value used for replica mode. Only needed if `replica.s3Credentials.create` is set to `true`. |
| replica.s3Credentials.secretName | string | `""` | S3 kubernetes secret name used for replica mode, leave it empty to auto-generate the secret name. |
| replica.sslMode | string | `"prefer"` | SSL connection config used for replica mode. |

### Other Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| annotations | object | `{}` | Additional annotations for created resources. |
| cnpg-operator.enabled | bool | `false` | Whether or not cnpg operator should be deployed (See. https://artifacthub.io/packages/helm/cloudnative-pg/cloudnative-pg?modal=values). |
| extraObjects | list | `[]` | Add extra specs dynamically to this chart. |
| fullnameOverride | string | `""` | String to fully override the default application name. |
| labels | object | `{}` | Additional cnpg cluster labels. |
| nameOverride | string | `""` | Provide a name in place of the default application name. |

## Maintainers

| Name | Email | URL |
| ---- | ------ | --- |
| this-is-tobi | <this-is-tobi@proton.me> | <https://this-is-tobi.com> |

## Sources

**Homepage:** <https://cloudnative-pg.io>

**Source code:**

* <https://github.com/this-is-tobi/helm-charts>
* <https://artifacthub.io/packages/helm/cloudnative-pg/cloudnative-pg>

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.16.0](https://github.com/norwoodj/helm-docs/releases/v1.16.0)
