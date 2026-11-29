# kubectl analytics

kubectl_analytics is a command-line tool that analyzes Kubernetes pod logs, events and resource states and prints the results per namespace. It reads the data directly from the Kubernetes API, runs locally and needs no external services or observability stack.

The tool is meant for debugging and troubleshooting. Developers can use it to debug workloads, platform engineers to check cluster health, and SREs to investigate incidents.

## Documentation

- [commands.md](commands.md) is the full command reference with all options, output columns and CSV files.
- [architecture.md](architecture.md) describes the package structure, the data flow and how to add a new command.
- [docker.md](docker.md) explains how to build and run the tool as a container image (in German).

## Commands

| Command | Report |
| --- | --- |
| `kubectl-analytics crds` | Instances of each CRD and the share of namespaces that use it |
| `kubectl-analytics istio` | Istio enrollment, traffic policies, security policies and ServiceEntries per namespace |
| `kubectl-analytics logs` | ERROR and WARN lines per container and the most common error patterns |
| `kubectl-analytics events` | Warning events per namespace and their most common reasons |
| `kubectl-analytics volumes` | PersistentVolumeClaims per namespace and a cluster-wide PersistentVolume summary |
| `kubectl-analytics deployments` | Health of Deployments, StatefulSets and DaemonSets down to the container |
| `kubectl-analytics adoption` | Per-namespace counts for limits, NetworkPolicies, Deployments, PDBs, HPAs, Flux and ArgoCD |

Every command supports `--namespace`, `--output table|csv` and `--output-dir`. With `--output table` (default) the tool renders tables in the terminal with Rich. With `--output csv` it writes one row per resource to stdout or, with `--output-dir`, to one file per report.

```bash
uv run kubectl-analytics crds --breakdown
uv run kubectl-analytics istio --traffic --external --policies
uv run kubectl-analytics logs --since 30m --errors
uv run kubectl-analytics events --namespace team-alpha --since 1h --details
uv run kubectl-analytics deployments --output csv --output-dir ./out/
```

## Design goals

- Read-only. The tool only reads from the Kubernetes API and never changes the cluster.
- No cluster-side components. The tool runs on the client and only needs `kubeconfig` access.
- Per namespace by default. Every view shows one row per namespace, and cluster-wide rollups come on top.
- Graceful degradation. Missing CRDs (Istio, Flux, ArgoCD not installed) count as 0 and do not crash the tool.

## Requirements

- Python >= 3.14
- A valid `kubeconfig` (`~/.kube/config`) or an in-cluster service account

## Installation

### As a global CLI tool (recommended)

```bash
# Build the wheel
uv build

# Install globally, kubectl-analytics is then available system-wide
uv tool install dist/kubectl_analytics-0.1.0-py3-none-any.whl

kubectl-analytics --help

# Reinstall after a new build
uv tool install --force dist/kubectl_analytics-0.1.0-py3-none-any.whl

# Uninstall
uv tool uninstall kubectl-analytics
```

### As a dependency of another project

```bash
uv add dist/kubectl_analytics-0.1.0-py3-none-any.whl
```

### Test locally without installing

```bash
uv run --with dist/kubectl_analytics-0.1.0-py3-none-any.whl kubectl-analytics --help
```

## Development

```bash
# Install dependencies including dev tools
uv sync

# Type checking
uv run pyright

# Linting
uv run ruff check

# Run directly from the source tree (without a build)
uv run python -m kubectl_analytics.main --help

# Build the wheel
uv build
# Result: dist/kubectl_analytics-0.1.0-py3-none-any.whl
#         dist/kubectl_analytics-0.1.0.tar.gz
```

The CI workflow in `.github/workflows/ci.yml` runs `uv sync --frozen`, `ruff check` and `pyright` on every push and pull request to `main`.
