# kubectl analytics command reference

This page documents every `kubectl-analytics` command with its options, output columns and example output. It also lists the CSV files each command writes and explains how the commands handle API errors.

## Command overview

| Command | Report |
| --- | --- |
| `kubectl-analytics crds` | Instances of each CRD and the share of namespaces that use it |
| `kubectl-analytics istio` | Istio enrollment, traffic policies, security policies and ServiceEntries per namespace |
| `kubectl-analytics logs` | ERROR and WARN lines per container and the most common error patterns |
| `kubectl-analytics events` | Warning events per namespace and their most common reasons |
| `kubectl-analytics volumes` | PersistentVolumeClaims per namespace and a cluster-wide PersistentVolume summary |
| `kubectl-analytics deployments` | Health of Deployments, StatefulSets and DaemonSets down to the container |
| `kubectl-analytics adoption` | Per-namespace counts for limits, NetworkPolicies, Deployments, PDBs, HPAs, Flux and ArgoCD |

## Options shared by all commands

| Option | Description |
| --- | --- |
| `--namespace`, `-n NS` | Evaluate only this namespace. |
| `--output`, `-o [table\|csv]` | Output format, `table` by default. |
| `--output-dir DIR` | Write CSV files to this directory instead of stdout. The tool creates the directory if it does not exist. |

Every command first lists all namespaces in the cluster, so the user needs the right to list namespaces. `--namespace` then limits the report to the given name. The tool does not check whether that namespace exists. For an unknown name, `istio` shows no rows.

`--output-dir` only applies to CSV output. With `--output table`, the tool prints the tables to the terminal and ignores the directory.

The tool loads the cluster configuration from the in-cluster service account if it runs inside a pod, otherwise from the local kubeconfig (`~/.kube/config`). If both fail, it prints `Cannot load kubeconfig` with the reason and exits with code 1. There are no options to select a kubeconfig file or a context.

## `kubectl-analytics crds`

This command shows the CRD adoption rate, that is how many instances of each CRD exist and in how many namespaces.

```bash
uv run kubectl-analytics crds --breakdown
```

```text
kubectl-analytics crds [--namespace NS] [--breakdown] [--output table|csv] [--output-dir DIR]
```

| Option | Description |
| --- | --- |
| `--breakdown` | Also show the instance count per namespace and CRD. Table output only, the CSV output ignores it. |

Output (`--output table`):

```text
                 Custom Resource Adoption
 CRD                                         NAMESPACES  INSTANCES  ADOPTION
 helmreleases.helm.toolkit.fluxcd.io        19 / 24      91         79%
 certificates.cert-manager.io               12 / 24      42         50%
 kustomizations.kustomize.toolkit.fluxcd.io 14 / 24      34         58%
 issuers.cert-manager.io                     8 / 24      18         33%
 backupschedules.velero.io                   2 / 24       5          8%
```

The tool sorts the table by the number of instances, highest first, and shows only CRDs with at least one instance. It lists the instances of each CRD through its storage version, one request per namespace. For cluster-scoped CRDs it sends one cluster-wide request and counts the instances under the key `(cluster)`, which counts as one namespace in the `NAMESPACES` and `ADOPTION` columns. `ADOPTION` is the share of evaluated namespaces with at least one instance, rounded down to a whole percent.

With `--breakdown`, a second table shows the raw instance count per namespace and CRD. It has one row per evaluated namespace. Each column header shows the first two dot-separated parts of the CRD name, for example `certificates.cert-manager`. The example is shortened to four CRDs:

```text
                               CRD Instances per Namespace
 NAMESPACE    helmreleases.helm  certificates.cert-manager  issuers.cert-manager  backupschedules.velero
 team-alpha   5                  3                          1                     1
 team-beta    2                  0                          0                     0
 platform     12                 8                          6                     4
```

CSV columns (`crds.csv`): `name`, `group`, `kind`, `namespace_count`, `total_namespaces`, `total_instances`, `adoption_pct` (rounded to one decimal place).

If listing a CRD fails in a namespace, the tool ignores the error and counts no instances there.

## `kubectl-analytics istio`

This command shows Istio service mesh usage. Without flags it shows the namespace enrollment. The flags `--traffic`, `--external` and `--policies` select other views and can be combined. As soon as one of them is set, the enrollment view is no longer shown.

```bash
uv run kubectl-analytics istio

# all views
uv run kubectl-analytics istio --traffic --external --policies
```

```text
kubectl-analytics istio [--traffic] [--external] [--policies]
                        [--namespace NS] [--output table|csv] [--output-dir DIR]
```

| Option | Description |
| --- | --- |
| `--traffic` | Show traffic resources per namespace. |
| `--external` | Show the ServiceEntries in detail. |
| `--policies` | Show security policies per namespace. |

The tool prints the selected views in the order enrollment, traffic, policies, external. If it cannot list the pods of a namespace, it leaves that namespace out of the enrollment, traffic and policies views. For Istio resources it tries the API versions `v1`, `v1beta1` and `v1alpha3` in this order. A missing resource type and any other API error count as `0`.

### Enrollment (default)

```text
           Istio Namespace Enrollment
 NAMESPACE    INJECTION  SIDECARS  PODS  COVERAGE
 team-alpha   yes        8         8     100%
 team-beta    no         0         5       0%
 platform     yes        12        14     85%
 legacy       no         0         3       0%
```

- `INJECTION` is `yes` if the namespace has the label `istio-injection=enabled`, otherwise `no`. The tool does not evaluate `istio.io/rev` or ambient mode labels.
- `SIDECARS` counts pods with a container named `istio-proxy` in `spec.containers`. The tool does not check whether the container is running, and it does not count native sidecars in `initContainers`.
- `COVERAGE` is `sidecars / pods`, rounded down. A namespace without pods shows `n/a`.

CSV columns (`istio.csv`): `namespace`, `injection_enabled`, `pod_count`, `sidecar_count`, `virtual_services`, `destination_rules`, `gateways`, `service_entries`, `workload_entries`, `peer_authentications`, `authorization_policies`, `mtls_mode`.

### Traffic (`--traffic`)

This view counts VirtualServices, DestinationRules, Gateways, ServiceEntries and WorkloadEntries per namespace:

```bash
uv run kubectl-analytics istio --traffic
```

```text
        Istio Traffic Policies per Namespace
 NAMESPACE    VirtualServices  DestinationRules  Gateways  ServiceEntries  WorkloadEntries
 team-alpha   4                2                 0         1               0
 platform     9                6                 2         3               2
 team-beta    0                0                 0         0               0
```

VirtualServices define routing rules (retries, timeouts, traffic splits). A namespace with Deployments but no VirtualServices relies on plain Kubernetes Service routing.

CSV columns (`istio-traffic.csv`): `namespace`, `virtual_services`, `destination_rules`, `gateways`, `service_entries`, `workload_entries`.

### External services (`--external`)

This view lists every ServiceEntry, that is every external service registered in the mesh:

```bash
uv run kubectl-analytics istio --external
```

```text
          Istio External Services (ServiceEntries)
 NAMESPACE  NAME              HOSTS                            RESOLUTION  PORTS
 platform   stripe-api        api.stripe.com                   DNS         443/HTTPS
 platform   internal-pg       postgresql.internal.example.com  DNS         5432/TCP
 team-alpha legacy-erp        legacy-erp.corp                  STATIC      8080/HTTP
```

ServiceEntries register external services such as databases, third-party APIs and legacy systems in the mesh. Traffic from a namespace to an external host without a ServiceEntry bypasses all mesh policies.

A port is shown as `<number>/<protocol>`. Without a protocol, the tool shows `TCP`. Without a resolution, it shows `NONE`.

CSV columns (`istio-external.csv`): `namespace`, `name`, `hosts`, `resolution`, `ports`. The CSV separates several hosts or ports with `; `.

### Security policies (`--policies`)

This view counts PeerAuthentications and AuthorizationPolicies per namespace and shows the mTLS mode:

```bash
uv run kubectl-analytics istio --policies
```

```text
       Istio Security Policies per Namespace
 NAMESPACE    PeerAuthentication  AuthorizationPolicies  mTLS-MODE
 team-alpha   1                   3                      STRICT
 platform     1                   8                      STRICT
 team-beta    0                   0                      none
```

`mTLS-MODE` comes from the PeerAuthentications in the namespace (`security.istio.io`, versions `v1` and `v1beta1`). The tool takes the mode of the first PeerAuthentication without workload selector. If every PeerAuthentication has a selector, it takes the mode of the first one. `none` means the namespace has no PeerAuthentication or the policy sets no mode. The tool does not evaluate the mesh-wide policy in the Istio root namespace.

CSV columns (`istio-policies.csv`): `namespace`, `peer_authentications`, `authorization_policies`, `mtls_mode`.

## `kubectl-analytics logs`

This command collects pod logs per namespace, counts ERROR and WARN lines and shows the most common error patterns.

```bash
uv run kubectl-analytics logs --namespace mysql-replica --tail 100

# Show error-pattern breakdown in a second table
uv run kubectl-analytics logs --errors

# Only logs from the last 30 minutes
uv run kubectl-analytics logs --since 30m --errors
```

```text
kubectl-analytics logs [--namespace NS] [--tail N] [--since DURATION]
                       [--errors] [--output table|csv] [--output-dir DIR]
```

| Option | Default | Description |
| --- | --- | --- |
| `--tail N` | `100` | Lines fetched per container via the Kubernetes logs API |
| `--since DURATION` | none | Return only lines newer than the given window. The Kubernetes API applies the filter (`sinceSeconds`). |
| `--errors` | off | Show the per-container error pattern table. Table output only. |

`DURATION` is a whole number followed by `s`, `m`, `h` or `d`, for example `30s`, `5m`, `1h` or `2d`. Any other value makes the tool print `Invalid --since value` and exit with code 1.

Output (`--output table`):

```text
            Pod Log Analysis
 NAMESPACE    POD               CONTAINER  LINES  ERRORS  WARNINGS  TOP ERROR PATTERN
 team-alpha   api-abc-xyz       api        1000   12      3         connection refused to …:…
 team-alpha   worker-def-456    worker     500    0       1         -
 team-beta    db-pod-ghi-789    postgres   200    0       0         -
```

The table has one row per container. The tool reads the containers in `spec.containers` and skips init containers. If the logs API answers with HTTP 400, for example for a container that is not running yet, the tool skips the container without a message. For other API errors it logs a warning and also skips the container.

With `--errors`, a second table shows the top error patterns per container. The table only appears if at least one container has error lines:

```text
           Log Error Patterns
 NAMESPACE    POD              CONTAINER  COUNT  PATTERN
 team-alpha   api-abc-xyz      api        8      ERROR connection refused to …:…
 team-alpha   api-abc-xyz      api        4      ERROR timeout waiting for …
```

The tool classifies lines as follows:

- A line counts as an error when it contains one of the words `ERROR`, `FATAL`, `CRITICAL`, `EXCEPTION`, `Exception` or `SEVERE`. The match is case-sensitive and needs whole words, so `NullPointerException` alone does not count.
- A line counts as a warning when it contains the word `WARN` or `WARNING`. A line can count as both.
- Pattern grouping replaces UUIDs, IPv4 addresses with optional port, ISO timestamps and bare numbers with `…`, so similar messages cluster together. The tool cuts each pattern to 120 characters and keeps the five most frequent patterns per container.

CSV columns (`logs.csv`): `namespace`, `pod`, `container`, `total_lines`, `error_count`, `warning_count`, `top_error_pattern`, `top_error_count`. The CSV contains only the most frequent pattern per container.

## `kubectl-analytics events`

This command inspects Kubernetes events to detect warnings and failure patterns. It shows a per-namespace summary of Warning events and their most common reasons. `--details` adds a table of individual events sorted by occurrence count.

```bash
uv run kubectl-analytics events

# Only events from the last 30 minutes
uv run kubectl-analytics events --since 30m

# Scope to one namespace and show individual events
uv run kubectl-analytics events --namespace team-alpha --since 1h --details

# Individual events including Normal events
uv run kubectl-analytics events --details --all-events
```

```text
kubectl-analytics events [--namespace NS] [--since DURATION] [--details] [--all-events]
                         [--output table|csv] [--output-dir DIR]
```

| Option | Default | Description |
| --- | --- | --- |
| `--since DURATION` | none | Only include events whose `lastTimestamp` is newer than the given window. Same format as for `logs`. |
| `--details` | off | Show individual events sorted by count |
| `--all-events` | off | Include Normal events in the `--details` table. Without it, the table lists Warning events only. Has no effect without `--details`. |

Output (`--output table`):

```text
        Kubernetes Event Warnings per Namespace
 NAMESPACE    TOTAL  WARNINGS  TOP REASONS
 team-alpha   42     8         BackOff×5, FailedScheduling×2, OOMKilling×1
 team-beta    15     0         -
 platform     67     21        BackOff×12, Unhealthy×6, FailedMount×3
```

- `TOTAL` is the number of events in the namespace after the `--since` filter.
- `WARNINGS` is the number of events with `type: Warning`.
- `TOP REASONS` shows up to five reasons of Warning events. The tool weights each reason with the event's `count` field, that is how often the Kubernetes API reports the event has fired.

With `--details`, a second table lists each event individually:

```text
                   Kubernetes Warning Event Details
 NAMESPACE    KIND  OBJECT           REASON            COUNT  COMPONENT  MESSAGE
 platform     Pod   api-abc-xyz      BackOff           12     kubelet    Back-off restarting failed container…
 platform     Pod   worker-def-456   Unhealthy         6      kubelet    Liveness probe failed: …
 team-alpha   Pod   job-ghi-789      FailedScheduling  2      scheduler  0/3 nodes are available…
```

The tool cuts messages to 120 characters. The table keeps the title "Kubernetes Warning Event Details" also with `--all-events`. If no event matches, the table output omits the details table.

The tool filters `--since` on the client. It fetches the full event list from the API and compares `lastTimestamp`, or `eventTime` if `lastTimestamp` is empty. Events without either timestamp always pass the filter. An event without a `count` counts as 1.

CSV columns (`events.csv`): `namespace`, `total_events`, `warning_count`, `top_reasons`. The CSV writes reasons as `BackOffx5; FailedSchedulingx2`. With `--details`, the tool also writes `events-details.csv` with the columns `namespace`, `object_kind`, `object_name`, `reason`, `count`, `component`, `message`.

## `kubectl-analytics volumes`

This command shows PersistentVolumeClaim usage per namespace with count, bound and pending state, requested and provisioned storage. It also shows a cluster-level summary of all PersistentVolumes with free capacity.

```bash
uv run kubectl-analytics volumes
```

```text
kubectl-analytics volumes [--namespace NS] [--output table|csv] [--output-dir DIR]
```

Output:

```text
         Volume Mounts per Namespace
 NAMESPACE    PVCs  BOUND  PENDING  REQUESTED   CAPACITY
 team-alpha   3     3      0        30.0 GiB    30.0 GiB
 team-beta    1     0      1         5.0 GiB           0
 platform     8     8      0       160.0 GiB   160.0 GiB
```

```text
     Persistent Volume Cluster Summary
 TOTAL PVs  CAPACITY     BOUND  AVAILABLE PVs  FREE
 15         250.0 GiB    12     3              50.0 GiB
```

| Column | Source |
| --- | --- |
| `PVCs` | count of PVCs in the namespace |
| `BOUND`, `PENDING` | PVCs in phase `Bound` or `Pending` |
| `REQUESTED` | sum of `spec.resources.requests.storage` across all PVCs in the namespace |
| `CAPACITY` (namespace table) | sum of `status.capacity.storage` for bound PVCs |
| `TOTAL PVs` | count of all PersistentVolumes in the cluster |
| `CAPACITY` (summary) | sum of `spec.capacity.storage` of all PVs |
| `BOUND` (summary) | PVs in phase `Bound` |
| `AVAILABLE PVs` | PVs in phase `Available` |
| `FREE` | total capacity of PVs in `Available` phase (provisioned but unclaimed) |

The tool converts storage quantities with the suffixes `Ki`, `Mi`, `Gi`, `Ti`, `Pi` and `K`, `M`, `G`, `T`, `P` to GiB. A value without suffix counts as bytes. The table shows a value of zero as `0`. The PV summary always covers the whole cluster, also with `--namespace`. If the tool cannot list the PVCs of a namespace, it skips the namespace without a message. If it cannot list the PVs, the summary shows zeros.

Actual filesystem usage (bytes written to disk) requires metrics-server or Prometheus and is not available via the Kubernetes API.

CSV files: `volumes.csv` with the columns `namespace`, `pvc_count`, `bound`, `pending`, `requested_gib`, `capacity_gib`, and `volumes-pv-summary.csv` with `total_pvs`, `total_capacity_gib`, `bound_pvs`, `available_pvs`, `available_gib`. The CSV rounds GiB values to two decimal places.

## `kubectl-analytics deployments`

This command shows workload health across Deployments, StatefulSets and DaemonSets. It compares desired and ready replicas, shows unavailable counts and breaks restarts down per container, including init containers and sidecars.

```bash
uv run kubectl-analytics deployments

# Scope to one namespace
uv run kubectl-analytics deployments --namespace team-alpha
```

```text
kubectl-analytics deployments [--namespace NS] [--output table|csv] [--output-dir DIR]
```

The table output always shows two tables.

Workload Health Overview, one row per workload:

```text
                    Workload Health Overview
 NAMESPACE    KIND         WORKLOAD          DESIRED  READY  UNAVAIL  RESTARTS  STATUS
 team-alpha   Deployment   api-server        3        3      0        0         OK
 team-alpha   Deployment   worker            2        1      1        5         DEGRADED
 team-alpha   StatefulSet  postgres          1        1      0        0         OK
 platform     DaemonSet    node-exporter     4        4      0        0         OK
```

Pod & Container Health, one row per container (app containers and sidecars), with init containers marked `init`:

```text
                              Pod & Container Health
 NAMESPACE    WORKLOAD    POD                  PHASE    CONTAINER      INIT  RESTARTS  STATE      REASON
 team-alpha   worker      worker-abc-xyz       Running  worker               5         waiting    CrashLoopBackOff
 team-alpha   worker      worker-abc-xyz       Running  istio-proxy          0         running    -
 team-alpha   postgres    postgres-0           Running  postgres             0         running    -
 platform     node-exporter node-exp-k8s-aaa  Running  node-exporter        0         running    -
```

| Column | Source |
| --- | --- |
| `DESIRED` | Deployment and StatefulSet: `spec.replicas`. DaemonSet: `status.desiredNumberScheduled`. |
| `READY` | Deployment and StatefulSet: `status.readyReplicas`. DaemonSet: `status.numberReady`. |
| `UNAVAIL` | Deployment: `status.unavailableReplicas`. StatefulSet: `spec.replicas - status.readyReplicas`, at least 0. DaemonSet: `status.numberUnavailable`. |
| `RESTARTS` | Sum of all container restart counts, init containers included, over the workload's pods |
| `STATUS` | `OK` if `UNAVAIL` is 0 and `READY` is at least `DESIRED`, otherwise `DEGRADED` |
| `PHASE` | Pod phase: `Running`, `Pending`, `Failed`, `Succeeded` or `Unknown` |
| `INIT` | The container comes from `status.initContainerStatuses` |
| `STATE` | `running`, `waiting`, `terminated` or `unknown` |
| `REASON` | `state.waiting.reason` or `state.terminated.reason` from the container status |

The tool finds the pods of a workload through the `matchLabels` of its selector. It ignores `matchExpressions`, so a workload whose selector has no `matchLabels` shows no pods. The container table lists init containers first, then the other containers, in the order of the pod status. A pod without container statuses gets one row with `-` as container name.

The tool highlights the reasons `CrashLoopBackOff`, `OOMKilled`, `Error`, `ImagePullBackOff`, `ErrImagePull`, `CreateContainerConfigError`, `RunContainerError`, `PostStartHookError` and `ContainerCannotRun` in red.

If listing a workload type or its pods fails, the tool logs a warning and continues with the next one.

CSV files: `workloads.csv` with the columns `namespace`, `kind`, `name`, `desired`, `ready`, `unavailable`, `total_restarts`, `is_healthy`, and `workload-containers.csv` with `namespace`, `workload_kind`, `workload_name`, `pod`, `phase`, `container`, `is_init`, `restart_count`, `state`, `reason`. Pods without container statuses do not appear in `workload-containers.csv`.

## `kubectl-analytics adoption`

This command shows per-namespace adoption metrics as raw counts for key platform capabilities.

```text
kubectl-analytics adoption [--namespace NS] [--output table|csv] [--output-dir DIR]
```

Output:

```text
             Adoption Rate per Namespace
 NAMESPACE    PODS  LIMITS  NETPOL  DEPLOYS  PDB  HPA  FLUX  ARGO
 team-alpha   8     8/8     yes     3        1    1    5     0
 team-beta    5     2/5     no      2        0    0    2     0
 platform     14    14/14   yes     7        4    3    12    0
```

| Column | Source |
| --- | --- |
| `PODS` | count of Pods in the namespace |
| `LIMITS` | pods in which every container sets both a CPU and a memory limit (`pods_with_limits / pod_count`) |
| `NETPOL` | at least one `NetworkPolicy` in the namespace |
| `DEPLOYS` | count of `Deployments` |
| `PDB` | count of `PodDisruptionBudgets` |
| `HPA` | count of Deployments that a `HorizontalPodAutoscaler` targets by name |
| `FLUX` | sum of `HelmReleases` and `Kustomizations`. The tool tries the API versions `v2`, `v2beta2`, `v2beta1` (HelmRelease) and `v1`, `v1beta2`, `v1beta1` (Kustomization) in this order and uses the first one the cluster serves. |
| `ARGO` | count of ArgoCD `Applications` (`argoproj.io/v1alpha1`) |

If the tool cannot list pods, NetworkPolicies, Deployments or HorizontalPodAutoscalers in a namespace, it logs a warning and leaves the namespace out. Errors when listing PodDisruptionBudgets, Flux or ArgoCD resources count as `0`.

CSV columns (`adoption.csv`): `namespace`, `pod_count`, `pods_with_limits`, `has_network_policy`, `deployment_count`, `pdb_count`, `hpa_count`, `flux_resources`, `argocd_resources`.

## Output formats

All commands support `--output table|csv`.

- `table` (default) renders the report in the terminal with Rich.
- `csv` writes one row per resource. Without `--output-dir`, the CSV goes to stdout. With `--output-dir`, each report goes to its own file.

| Command | CSV files |
| --- | --- |
| `crds` | `crds.csv` |
| `istio` | `istio.csv`, `istio-traffic.csv`, `istio-policies.csv`, `istio-external.csv`, depending on the selected views |
| `logs` | `logs.csv` |
| `events` | `events.csv`, with `--details` also `events-details.csv` |
| `volumes` | `volumes.csv`, `volumes-pv-summary.csv` |
| `deployments` | `workloads.csv`, `workload-containers.csv` |
| `adoption` | `adoption.csv` |

If a command writes several CSV reports to stdout, the blocks follow each other, each with its own header line.

```bash
# stream CSV to stdout
kubectl-analytics istio --external --output csv > external-services.csv

# write to directory
kubectl-analytics crds --output csv --output-dir ./out/
```
