# kubectl analytics architecture

This page describes how the `kubectl_analytics` package is built. It covers the modules, the data flow from the command line to the output, how the tool talks to the Kubernetes API and how to add a new command.

## Package layout

| Module | Content |
| --- | --- |
| `main.py` | Typer app with one function per command, the shared helpers and the entry point `main()` |
| `kubectl.py` | Configuration loading, namespace listing, shared helpers for custom resources, the `crds` and `adoption` collectors |
| `kubectl_istio.py` | Collectors for the `istio` command (enrollment, traffic and security counts, ServiceEntries) |
| `kubectl_logs.py` | Collector for the `logs` command, including error and warning classification and pattern grouping |
| `kubectl_events.py` | Collectors for the `events` command (namespace summary and event details) |
| `kubectl_volumes.py` | Collector for the `volumes` command (PVCs per namespace, PV summary) |
| `kubectl_deployments.py` | Collector for the `deployments` command (workloads, pods, container states) |
| `output_table.py` | Rich table renderers, one `render_*` function per view |
| `output_csv.py` | CSV renderers, one `render_*` function per view |

The package depends on `kubernetes` (official Python client), `rich` (terminal tables and status spinner) and `typer` (command-line parsing). `pyproject.toml` registers the entry point `kubectl-analytics = "kubectl_analytics.main:main"` and builds the wheel with hatchling.

## Data flow

Every command runs through the same four steps:

1. Typer parses the options and calls the command function in `main.py`. Commands with `--since` (`logs`, `events`) first convert the duration to seconds with `_parse_since_seconds`.
2. `_resolve_namespaces` calls `_bootstrap`, which loads the cluster configuration, and then lists all namespaces with `kubectl.get_namespaces()`. With `--namespace`, it reduces the list to that name. It returns the `NamespaceInfo` objects (name and labels, used by `istio`) and the plain names (used by all other collectors).
3. The command calls one collector function inside a `console.status(...)` spinner. The collector queries the API per namespace and returns a list of dataclasses, for example `list[CRDStat]` or `list[PodLogStat]`. `volumes` also returns a `PVSummary`.
4. The command passes the result to a renderer. For `--output table`, a function from `output_table.py` builds a `rich.table.Table` and the command prints it to the console. For `--output csv`, a function from `output_csv.py` returns the CSV text and `_emit` writes it to stdout or to `<output-dir>/<name>.csv`.

`OutputTarget` bundles the format and the output directory. `_render(data, target, name, table_fn, csv_fn)` picks the matching renderer for commands with a single view. Commands with two tables (`crds --breakdown`, `logs --errors`, `events --details`, `volumes`, `deployments`) call the renderers directly.

The data models live in the collector modules next to the code that fills them:

| Module | Dataclasses |
| --- | --- |
| `kubectl.py` | `NamespaceInfo`, `CRDStat`, `AdoptionStat` |
| `kubectl_istio.py` | `IstioNamespaceStat`, `ServiceEntryStat` |
| `kubectl_logs.py` | `PodLogStat` |
| `kubectl_events.py` | `EventNamespaceStat`, `EventDetail` |
| `kubectl_volumes.py` | `VolumeStat`, `PVSummary` |
| `kubectl_deployments.py` | `WorkloadHealth`, `PodHealth`, `ContainerHealth` and the enums `ContainerState`, `PodPhase` |

Both renderer modules import these dataclasses. The collectors do not know about the output format.

## Access to the Kubernetes API

The tool does not run the `kubectl` binary. It uses the API classes of the `kubernetes` Python client:

| API class | Used for |
| --- | --- |
| `CoreV1Api` | Namespaces, pods, pod logs, events, PVCs, PVs |
| `AppsV1Api` | Deployments, StatefulSets, DaemonSets |
| `AutoscalingV2Api` | HorizontalPodAutoscalers |
| `NetworkingV1Api` | NetworkPolicies |
| `PolicyV1Api` | PodDisruptionBudgets |
| `ApiextensionsV1Api` | CustomResourceDefinitions |
| `CustomObjectsApi` | Instances of CRDs, Istio resources, Flux and ArgoCD resources |

`kubectl.load_config()` tries `config.load_incluster_config()` first and falls back to `config.load_kube_config()`, which reads the local kubeconfig. The tool has no options for a kubeconfig path or a context.

Only the namespace list, the CRD list, the instances of cluster-scoped CRDs and the PV list use cluster-wide requests. All other requests target one namespace. A collector loops over the namespace names and sends one list request per namespace and resource type. The requests use neither pagination nor an explicit timeout.

Two helpers in `kubectl.py` handle custom resources. `kubectl_istio.py` imports them as well:

- `_custom_list(custom, group=..., version=..., namespace=..., plural=...)` lists a custom resource in a namespace, or cluster-wide if `namespace` is `None`.
- `_count_custom(custom, group, versions, namespace, plural)` tries the given API versions in order and returns the item count of the first version that answers. If no version answers, it returns 0. This is how the tool supports CRDs that different clusters serve under different versions, for example Flux (`v2`, `v2beta2`, `v2beta1`) or Istio networking (`v1`, `v1beta1`, `v1alpha3`).

For CRD statistics, `_storage_version` picks the version marked as storage version in the CRD spec, otherwise the first listed version.

### Error handling

There is no central error handling. Each collector catches `ApiException` itself:

- A 404 on a custom resource means the resource type is not installed and counts as 0.
- If a required list fails for a namespace (for example pods in `adoption`, `istio` or `logs`), the collector skips the namespace. Some collectors log a warning through the `logging` module, others skip silently.
- Optional counts (PDBs, Flux, ArgoCD, Istio resources, CRD instances) fall back to 0 on any API error.

The CLI does not catch errors from listing namespaces, CRDs or other requests outside the collectors' `try` blocks. Such an error ends the command with a Python traceback.

## Output and visualization

`output_table.py` builds every table with `box.SIMPLE_HEAD`, a title and a cyan first column. The functions only return `Table` objects and never print. `main.py` prints them through a shared `rich.console.Console`. The tables use Rich markup for colors:

- Green and red for `yes` and `no` and for `OK` and `DEGRADED`. Pod phases and container states have their own colors, for example green for `Running` and red for `Failed`.
- Red for error counts, unavailable replicas, restarts in the container table and problem reasons such as `CrashLoopBackOff`. Yellow for warnings, pending PVCs and workload restarts.
- Dimmed `0` or `-` for empty values.
- The mTLS mode `STRICT` is green, `PERMISSIVE` yellow, `DISABLE` red and `none` dimmed.

`output_csv.py` writes CSV with `csv.DictWriter`. Each function defines its column list explicitly and returns a string. The renderers join lists such as hosts, ports or event reasons with `; ` in one cell. The CSV contains plain values without Rich markup.

The status spinner, the tables and the error messages of `main.py` all go through the same `Console`, which writes to stdout. CSV without `--output-dir` goes to stdout via `print`. Warnings from the collectors go through `logging` to stderr.

## Adding a new command

The existing commands follow one pattern. A new command `example` needs changes in four places:

1. Create a collector module `kubectl_analytics/kubectl_example.py`. It defines a dataclass for one row and a function `get_example_stats(namespace_names: list[str]) -> list[ExampleStat]`. The function creates the needed API class (for example `client.CoreV1Api()`), loops over the namespaces, catches `ApiException` per namespace and appends one dataclass per row. Use `_count_custom` from `kubectl.py` for custom resources with several API versions.
2. Add `render_example(stats: list[ExampleStat]) -> Table` to `output_table.py`. Like the existing renderers, it creates `Table(title=..., box=box.SIMPLE_HEAD)`, adds the first column `NAMESPACE` with `style="cyan", no_wrap=True` and calls `add_row` once per stat.
3. Add `render_example(stats: list[ExampleStat]) -> str` to `output_csv.py`. Define the field list, create the writer with `_buf(fields)` and write one row per stat.
4. Add the command function to `main.py`:

```python
@app.command()
def example(
    namespace: Annotated[str | None, typer.Option(
        "--namespace", "-n", help="Limit to one namespace")] = None,
    output: Annotated[OutputFormat, typer.Option(
        "--output", "-o")] = OutputFormat.table,
    output_dir: Annotated[Path | None, typer.Option(
        "--output-dir")] = None,
) -> None:
    """One-line description, shown by --help."""
    _, ns_names = _resolve_namespaces(namespace)
    target = OutputTarget(output, output_dir)

    with console.status("Collecting example statistics…"):
        stats = kubectl_example.get_example_stats(ns_names)

    _render(
        stats, target, "example",
        output_table.render_example,
        output_csv.render_example,
    )
```

Also add `kubectl_example` to the `from . import (...)` block at the top of `main.py`. If the command needs namespace labels, use the first return value of `_resolve_namespaces` as `istio` does. A command with a `--since` option converts it with `_parse_since_seconds` before `_resolve_namespaces`.

Finally, document the command in [commands.md](commands.md) and check the code with `uv run ruff check` and `uv run pyright`.
