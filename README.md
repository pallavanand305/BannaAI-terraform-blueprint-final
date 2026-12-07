# BannaAI Terraform Blueprint (Final)

A Terraform blueprint repository for provisioning infrastructure components (modules, environment configuration, and policies).

## What it does

- Defines Terraform configuration at the root (`main.tf`, `providers.tf`, `versions.tf`, `variables.tf`, `outputs.tf`).
- Organizes reusable infrastructure code under `modules/` and environment-specific files under `environments/`.
- Includes policy files under `policy/` and a helper `Makefile`.

## Tech stack

- Terraform / HCL
- Make (helper commands)

## Project layout

- `main.tf`, `providers.tf`, `versions.tf`, `variables.tf`, `outputs.tf` – root Terraform config
- `modules/` – Terraform modules
- `environments/` – environment-specific configuration
- `policy/` – policy definitions
- `Makefile` – convenience commands

## Setup

### Prerequisites

- Terraform installed

### Configure

Review `variables.tf` and environment files under `environments/` and provide required variable values (via `terraform.tfvars` or CLI flags) for your target environment.

## Run

```bash
terraform init
terraform plan
terraform apply
```

## Usage example

```bash
terraform fmt -recursive
terraform validate
```
