# KubeServe

KubeServe is a production-ready Kubernetes microservices architecture designed for scalability, security, and ease of deployment.

I designed and implemented KubeServe, a fully production-ready Kubernetes-based microservices architecture aimed at deploying scalable, secure, and observable cloud-native applications.

This project showcases real-world DevOps and Kubernetes practices suitable for enterprise workloads, covering end-to-end delivery pipelines, GitOps workflows, and complete observability.

## Features
- Helm-based deployments
- Jenkins CI/CD pipelines
- GitOps with ArgoCD
- TLS via Cert-Manager
- Monitoring with Prometheus & Grafana
- Logging with Fluent Bit and Elasticsearch
- Secrets with Vault
- Stateful apps with persistent volumes

## Folder Structure

- `charts/` - Helm charts for each service
- `manifests/` - Kubernetes manifests for ingress, monitoring, logging, storage, and security
- `jenkins/` - Jenkins pipeline and scripts
- `argocd/` - ArgoCD applications
- `vault/` - Secrets configuration

---

This setup reflects best practices for deploying and managing Kubernetes workloads in production.
