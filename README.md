# Kubernetes Ingress Lab

This project demonstrates how to configure and test **Kubernetes Ingress** using **Minikube** and the **NGINX Ingress Controller**.

## Overview

The lab covers the core concepts of Ingress in Kubernetes, including:

- Enabling the NGINX Ingress Controller
- Deploying backend applications and internal services
- Configuring path-based routing
- Configuring host-based routing
- Understanding `Prefix` vs `Exact` path types
- Using a default backend for unmatched requests

## Lab Files

- `deployments-and-services.yaml`  
  Deploys the backend applications and their ClusterIP services:
  - `webapp-svc`
  - `api-svc`
  - `admin-svc`

- `ingress-basic-path.yaml`  
  Demonstrates basic path-based routing:
  - `/` → `webapp-svc`
  - `/api` → `api-svc`

- `ingress-host-based.yaml`  
  Demonstrates host-based routing:
  - `myapp.local` → `webapp-svc`
  - `api.myapp.local` → `api-svc`
  - `admin.myapp.local` → `admin-svc`

- `04-ingress-default-backend.yaml`  
  Demonstrates how to use a default backend for unmatched requests.

- `ingress-path-types.yaml`  
  Demonstrates the difference between:
  - `Prefix`
  - `Exact`

- `ingress-full-lab.yaml`  
  Full path-based routing example:
  - `/` → `webapp-svc`
  - `/api` → `api-svc`
  - `/admin` → `admin-svc`

## Prerequisites

Before running this lab, make sure you have:

- [Minikube](https://minikube.sigs.k8s.io/docs/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- Git
- A GitHub account

## Setup Steps

### 1. Start Minikube

```bash
minikube start
