# Kubernetes Cluster Bootstrap (The Hard Way)

This repository contains the manual configuration, systemd units, and PKI scripts required to bootstrap a High Availability Kubernetes cluster from scratch on Linux virtual machines.

## Infrastructure Dependencies

This project relies on bare-metal infrastructure provisioned via Terraform. 
The compute resources (Control Plane and Worker Nodes) are managed in the **Homelab Ops** repository.

* **Infrastructure Repo:** [homelab-ops](https://github.com/vsingh55/homelab-ops)
* **Target Zone:** Zone A (Lab)
* **Topology:**
    * 1x Jumpbox (Admin)
    * 1x Control Plane
    * 2x Worker Nodes

## Architecture
<!-- 
* **CNI:** Cilium (or Calico)
* **Container Runtime:** containerd
* **Etcd:** External/Stacked Topology -->