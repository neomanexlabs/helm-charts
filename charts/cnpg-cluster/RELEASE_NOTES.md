## cnpg-cluster 2.0.1

A patch release for clusters with `networkPolicy.enabled: true` on a CNI that enforces NetworkPolicy.

**What changed**

- Instances of a cluster can reach each other on TCP 8000, the instance manager status endpoint, in both directions, beside replication on 5432. CloudNativePG instances call this endpoint on each other (the primary isolation check and failover), and an enforcing CNI dropped those calls.
- The pooler policy allows metrics scraping on TCP 9127 only from `networkPolicy.prometheusNamespace` (and `networkPolicy.prometheusPodSelector` when set), like the cluster policy does for 9187. Before, 9127 was open to every namespace. With `prometheusNamespace` empty it stays open to any namespace, as before.

**Upgrading**

No value changes are needed. With `prometheusNamespace` set, check that your Prometheus runs in that namespace before upgrading, or pooler metrics stop being scraped.

## cnpg-cluster 2.0.0

This release makes the NetworkPolicies work on a CNI that enforces them (Cilium, Calico, GKE Dataplane V2). It is a major release because one value becomes required when `networkPolicy.enabled` is true.

**Breaking change**

- `networkPolicy.apiServer.cidr` is required when `networkPolicy.enabled` is true and a rendered policy has egress rules (the default). The CloudNativePG instance manager and PgBouncer both talk to the Kubernetes API server, and a NetworkPolicy can only reach it by IP address. A render without the value fails and names it. Installs with `networkPolicy.enabled: false` (the default) are not affected.

**What changed**

- New `networkPolicy.apiServer.cidr` and `networkPolicy.apiServer.port` (default `443`). Both the cluster and the pooler policy render an egress rule to that address and port. Before, instance pods reached the API server only through the HTTPS backup rule to `0.0.0.0/0`, and pooler pods could not reach it at all.
- New `networkPolicy.egress.allowGkeMetadataServer` (default `false`) renders egress to the GKE metadata server, `169.254.169.254/32` on TCP 80. Turn it on when backups authenticate through GKE Workload Identity.
- DNS egress in both policies now targets the `kube-dns` and `node-local-dns` pods in the `kube-system` namespace, on UDP and TCP 53. The pooler policy allowed UDP only, and neither policy allowed NodeLocal DNSCache. The cluster rule no longer matches `kube-dns` pods in other namespaces; add an `additionalEgress` rule if your DNS runs elsewhere.
- The ingress rule from the `cnpg-system` namespace allows TCP 8000, the instance manager status endpoint the operator polls, beside 5432 and 9187.

**Upgrading**

With `networkPolicy.enabled: false` there is nothing to do: the rendered manifests are identical to 1.1.0 apart from the chart label.

With network policies on, set the API server address before upgrading. Read the endpoint address and port (the endpoint port, which is not always the `kubernetes` Service port 443):

```sh
kubectl get endpointslices -n default -l kubernetes.io/service-name=kubernetes \
  -o jsonpath='{.items[*].endpoints[*].addresses[*]} {.items[*].ports[*].port}'
```

Then set, for example:

```yaml
networkPolicy:
  apiServer:
    cidr: 10.0.0.2/32   # the address above as a /32; a range when the control plane has several addresses
    port: 443           # the port above
```

On GKE with backups through Workload Identity, also set `networkPolicy.egress.allowGkeMetadataServer: true`.

## cnpg-cluster 1.1.0

**What changed**

- New `backup.method` value. `barmanObjectStore` (the default) keeps the object store on the `Cluster`, as before. `plugin` uses the [Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/): the chart renders an `ObjectStore` (`barmancloud.cnpg.io/v1`) holding the destination, credentials, WAL and data settings and the retention policy, adds the plugin to `Cluster.spec.plugins` as WAL archiver, and renders the `ScheduledBackup` with `method: plugin`. Every `backup.gcs`, `backup.s3`, `backup.azure`, `backup.wal` and `backup.data` value applies to both methods.
- New `backup.plugin` values: `name`, `objectStoreName` (defaults to the cluster name), `serverName` and `instanceSidecarConfiguration` (sidecar resources, env, log level, retention check interval).

**Upgrading**

No values changes. With `backup.method` left at its default the rendered manifests are identical to 1.0.0 apart from the chart label and one comment.

To move an existing cluster to the plugin, install the plugin in the operator namespace first (it needs cert-manager), then set `backup.method: plugin` and upgrade. Keep the same bucket and path: the plugin reads and writes the same Barman archive, so earlier backups stay usable for recovery. The upgrade adds a sidecar to every instance, so the operator restarts the replicas one by one and then switches the primary over. Workload Identity keeps working because the sidecar runs under the instance service account. Metric names change from `cnpg_collector_*` to `barman_cloud_cloudnative_pg_io_*`; update dashboards and alerts that read the old names.

## cnpg-cluster 1.0.0

First public release of the chart.

**What it does**

- Renders a CloudNativePG `Cluster` from one values file, with optional PgBouncer `Pooler` resources, a `ScheduledBackup`, a `PodMonitor`, NetworkPolicies and External Secrets Operator resources.
- Defaults suit spot and preemptible nodes: immediate failover, PVC reuse after a node is reclaimed, preferred anti-affinity, and tolerations for both instances and poolers.
- An optional replica recovery CronJob rebuilds replicas stuck in CrashLoopBackOff, deletes orphaned instance pods that can never schedule, and fails when the read-write Service has no endpoints.

**Fixed in this release**

- An S3 backup with `backup.s3.region` set rendered the `s3Credentials` key twice. It renders once.
- A `pooler.instances` entry without a `pgbouncer` block failed the render. It now uses the documented defaults.
- Azure backups wrote to an `azure://` destination that Barman does not accept. The destination is now `https://<storageAccount>.blob.core.windows.net/<container>/<path>`, and `backup.azure.storageAccount` is required for the Azure provider.
- With superuser access on and no secret supplied, the cluster referenced a superuser secret that nothing created. The reference is now rendered only when a secret will exist; otherwise the operator generates `<cluster>-superuser`.
- `podAnnotations` is declared in `values.yaml`.
- The `helm.sh/chart` label drops build metadata from the version instead of rewriting it.

**Defaults to know**

- `auth.superuser.enabled` is `false`, as in CloudNativePG.
- `backup.gcs.gkeEnvironment` is `false`. Set it to `true` to authenticate to GCS through GKE Workload Identity.
- `externalSecrets.provider` has no default. With `externalSecrets.enabled` and no `externalSecrets.secretStore.name`, the render fails until you choose `gcpsm`, `aws`, `vault` or `azurekv`.
- `replicaRecovery.image` is `alpine/k8s:1.33.5`, a pinned image with the Kubernetes CLI and a POSIX shell.
- A secret from `auth.appUser` or `externalSecrets.appUserSecret` sets the owner password only when `bootstrap.initdb.secret.name` names it. Otherwise the operator generates the password in `<cluster>-app`.
- An empty `postgresql.pg_hba` allows scram-sha-256 password logins from the RFC 1918 private ranges only.

**Upgrade notes**

- Pooler pods carry the chart version label, so upgrading the chart rolls them. PostgreSQL instance pods are not restarted by a chart upgrade.
- When you move an existing cluster onto this chart, compare `helm template` against the live `Cluster` first and set any of the defaults above explicitly where they differ.
