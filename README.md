# Kubernetes Ansible Configuration

Ansible automation for configuring Amazon EKS worker nodes and generating monitoring configurations for the mBeautyCakes Kubernetes GitOps platform.

## Project Overview

This repository automates EKS worker configuration using AWS EC2 dynamic inventory and AWS Systems Manager (SSM).

## Environment

| Component | Configuration |
|---|---|
| AWS Region | ap-south-1 |
| EKS Cluster | k8s-capstone-dev |
| Node Group | k8s-capstone-dev-workers |
| Operating System | Amazon Linux 2023 |
| Ansible Connection | amazon.aws.aws_ssm |
| Node Exporter | 1.13.1 |
| Metrics Port | 9100 |

## Repository Structure

- `inventory/` - AWS EC2 dynamic inventory and worker group variables
- `playbooks/` - Ansible execution playbooks
- `roles/node-setup/` - OS configuration and security hardening
- `roles/node-exporter/` - Node Exporter installation and systemd service
- `roles/prometheus-config/` - Prometheus ScrapeConfig generation
- `roles/alertmanager/` - Alertmanager Helm values generation


## Requirements
- Python 3
- Ansible
- AWS CLI
- AWS credentials configured through an AWS profile
- Amazon SSM Session Manager plugin
- Ansible Amazon AWS collection (version 12.1.0)
- Dedicated S3 bucket for SSM file transfers
- Required IAM permissions for EC2, SSM and S3

## Install Ansible Collection

```bash
ansible-galaxy collection install -r requirements.yml
```

## AWS Environment Setup

```bash
export AWS_PROFILE=default
export AWS_DEFAULT_REGION=ap-south-1
export ANSIBLE_SSM_BUCKET="<your-existing-ssm-transfer-bucket>"
aws sts get-caller-identity
```

Do not store AWS credentials or Slack webhook values in this repository.

## Inventory Verification

List discovered inventory hosts:

```bash
ansible-inventory --graph
```

Verify connectivity to EKS worker nodes through AWS SSM:

```bash
ansible eks_workers -m ansible.builtin.ping
```

## Playbook Execution

Run syntax checks before execution:

```bash
ansible-playbook --syntax-check playbooks/node-setup.yml
ansible-playbook --syntax-check playbooks/node-exporter.yml
ansible-playbook --syntax-check playbooks/prometheus-config.yml
ansible-playbook --syntax-check playbooks/alertmanager.yml
```

Execute the playbooks:

```bash
ansible-playbook playbooks/node-setup.yml
ansible-playbook playbooks/node-exporter.yml
ansible-playbook playbooks/prometheus-config.yml
ansible-playbook playbooks/alertmanager.yml
```

Run node configuration playbooks only after verifying the target inventory and AWS SSM connectivity.

## GitOps Integration

This repository generates configuration files consumed by the separate GitOps repositories.

### Generated Files

- Prometheus ScrapeConfig: `../k8s-gitops-config/environments/monitoring/eks-node-exporters.yaml`
- Alertmanager Helm values: `../k8s-gitops-platform/helm/monitoring/kube-prometheus-stack/values-alertmanager-ansible.yaml`

The Alertmanager configuration references an existing Kubernetes Secret for the Slack webhook. Secret values are not stored in this repository.

## Verified Implementation Results

- AWS EC2 dynamic inventory discovered both EKS worker nodes.
- Ansible connectivity through AWS Systems Manager was successful.
- Node setup configuration was applied to both workers.
- Node Exporter 1.13.1 is running as a systemd service on both workers.
- Prometheus successfully scraped both EKS Node Exporter targets.
- The `node_uname_info` metric was verified for both workers.
- Alertmanager Slack delivery was tested with both FIRING and RESOLVED notifications.

## Security Practices

- Uses AWS Systems Manager instead of direct SSH access for worker-node management.
- Uses a dedicated S3 bucket for SSM file transfers.
- Keeps AWS credentials and Slack webhook values outside Git.
- Uses a Kubernetes Secret for the Alertmanager Slack webhook.

## Latest Node Exporter verification

On 8 December 2026, the Node Exporter playbook passed check-mode
and normal execution on both EKS workers.

- Check mode: `ok=9`, `changed=0`, `failed=0`, `skipped=4`
  on each worker.
- Normal execution: `ok=12`, `changed=0`, `failed=0`, `skipped=1`
  on each worker.
- Prometheus verified both Node Exporter targets UP.

Relevant commits:
- `a111e40` — Node Exporter check-mode verification fix.
- `dfd0cfa` — Node Exporter scrape job label alignment.
- GitOps Config commit `5d424fe` aligns the ScrapeConfig job name.

## Project Status

Core Ansible automation and EKS monitoring integration have been implemented and tested. Refer to the project documentation and GitOps repositories for the complete deployment configuration.
