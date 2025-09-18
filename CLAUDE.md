# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About this Repository

This repository contains the official Helm chart for VolSync, a Kubernetes operator that performs asynchronous replication of persistent volumes. VolSync supports multiple replication methods including Rclone, Restic, and Rsync-based replication.

## Chart Structure

- `volsync/Chart.yaml` - Main chart metadata and version information
- `volsync/values.yaml` - Default configuration values for the chart
- `volsync/templates/` - Kubernetes resource templates
- `volsync/crds/` - Custom Resource Definitions for ReplicationSource and ReplicationDestination
- `volsync/templates/_helpers.tpl` - Helm template helpers and functions

## Common Commands

### Linting
```bash
make lint
# or directly:
helm lint volsync
```

### Installing the Chart Locally
```bash
helm install volsync ./volsync
```

### Updating Chart Dependencies
```bash
helm dependency update volsync
```

### Template Rendering (for debugging)
```bash
helm template volsync ./volsync
```

## Key Components

### Container Images
The chart manages four main container images:
- **Main operator**: `quay.io/backube/volsync`
- **Rclone mover**: `quay.io/backube/volsync-mover-rclone`
- **Restic mover**: `quay.io/backube/volsync-mover-restic`
- **Rsync mover**: `quay.io/backube/volsync-mover-rsync`

Each image can be configured via repository/tag or by direct SHA hash using the `.image` field.

### Security Context
The chart includes security configurations:
- Runs as non-root by default
- Includes OpenShift SecurityContextConstraint (SCC) support
- Configurable pod and container security contexts

### RBAC and Service Account
- Creates ClusterRole for operator management
- Separate ClusterRole for metrics reading
- Leader election role and binding
- Configurable ServiceAccount with optional annotations

## Chart Versioning

- Chart version: 0.4.0
- App version: 0.4.0
- Minimum Kubernetes: 1.20+
- Requires CSI snapshot support

## Development Notes

- The chart follows standard Helm conventions
- Uses the `_helpers.tpl` pattern for reusable template functions
- Supports both OpenShift and standard Kubernetes deployments
- Single replica deployment with leader election for high availability