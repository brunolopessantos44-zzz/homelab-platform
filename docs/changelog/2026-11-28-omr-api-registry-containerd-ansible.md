# Resolve `omr-api` ImagePullBackOff via `containerd` 2.x Registry Config & Ansible Automation

**Date:** 2026-11-28

## Objective

Resolve the `ImagePullBackOff` / `ErrImagePull` failure affecting the `omr-api` deployment in the `omr-saas` namespace, enable `containerd` 2.x on Kubernetes worker nodes to pull images over HTTP from the internal `local-registry` (`NodePort 30500`), and automate that configuration idempotently from an external Ansible control node without hardcoding real IP addresses.

## Changes Applied

- **Internal Registry Image Delivery & Deployment Fix (`omr-saas`):**
  - Pushed image `omr-api:0.1.0` to `local-registry` (`NodePort 30500`).
  - Updated the `omr-api` deployment in namespace `omr-saas` to reference the internal registry image (`<REGISTRY_HOST_IP>:30500`).
- **`containerd` 2.x CRI Registry Compatibility (`k8s-worker-1`, `k8s-worker-2`):**
  - Updated `/etc/containerd/config.toml` under `[plugins.'io.containerd.cri.v1.images'.registry]` to set `config_path = '/etc/containerd/certs.d'`.
  - Created `/etc/containerd/certs.d/<REGISTRY_HOST_IP>:30500/hosts.toml` on both worker nodes to permit HTTP registry pulls at the CRI layer.
- **Ansible Automation (Personal Laptop Control Node):**
  - Created an idempotent Ansible playbook (`containerd-http-registry.yml`) executed from the operator's personal laptop (acting as the external Ansible control node, with local inventory and zero real IPs hardcoded in the playbook) to apply and validate the `containerd` 2.x configuration across `k8s-worker-1` (`<K8S_WORKER_01_IP>`) and `k8s-worker-2` (`<K8S_WORKER_02_IP>`).
- **Architecture Documentation Updates:**
  - Updated [`docs/architecture/current-topology.md`](../architecture/current-topology.md) to reflect `omr-api:0.1.0` (`1/1 Running` on `k8s-worker-2`), the `containerd` 2.x `certs.d` HTTP registry flow, and the external Ansible control node architecture.
  - Updated [`docs/architecture/improvement-roadmap.md`](../architecture/improvement-roadmap.md) to mark Milestone `1.1` as completed and align Milestone `4.1` with the external Ansible workflow.

## Verification

- Confirmed `omr-api` pod in `omr-saas` transitioned from `ImagePullBackOff` to `1/1 Running` on `k8s-worker-2` pulling `omr-api:0.1.0` from `local-registry` (`NodePort 30500`).
- Confirmed idempotent Ansible playbook execution (`containerd-http-registry.yml`) across `k8s-worker-1` and `k8s-worker-2`.
- Verified Zero Leak Policy compliance across all modified documentation files via `git diff` and regex scanning before staging and committing.

## How It Works & Key Concepts

- **Why `containerd` 2.x Broke Legacy Registry Mirrors:** In `containerd` 1.x, inline `[plugins."io.containerd.grpc.v1.cri".registry.mirrors]` blocks inside `/etc/containerd/config.toml` were commonly used for HTTP registries. In `containerd` 2.x, the CRI plugin uses `[plugins.'io.containerd.cri.v1.images'.registry]` with `config_path = '/etc/containerd/certs.d'`, delegating registry endpoints and HTTP/TLS behavior to per-host `hosts.toml` files without requiring full daemon configuration rewrites for each new registry.
- **Why Run Ansible from an External Control Node:** Keeping the Ansible control node, inventory, and playbooks on a personal workstation isolates configuration management tooling from Kubernetes cluster nodes, simplifies idempotent fleet updates across `k8s-worker-1` and `k8s-worker-2`, and keeps environment-specific IPs out of shared playbooks.
