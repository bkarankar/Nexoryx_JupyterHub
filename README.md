# Nexoryx_JupyterHub

Production-ready JupyterHub platform for Kubernetes with:

- JupyterHub
- KubernetesSpawner
- Persistent Storage
- Multi-user notebook servers
- Spark integration
- PostgreSQL
- Redis
- NGINX Ingress
- HTTPS-ready architecture
- Resource limits
- Monitoring support

## Features

- Kubernetes-native JupyterHub deployment
- Multi-user notebook environments
- Persistent user storage
- Spark integration
- PostgreSQL backend
- Redis cache
- Horizontal scaling
- NGINX Ingress support
- Resource quotas
- Secrets management
- Production-ready manifests

## Stack

- Kubernetes
- JupyterHub
- Docker
- PostgreSQL
- Redis
- Spark
- NGINX Ingress
- Prometheus
- Grafana

## Deployment

```bash
kubectl apply -f kubernetes/
```

## Namespace

```bash
nexoryx-jupyterhub
```

## Components

- JupyterHub
- PostgreSQL
- Redis
- Notebook Pods
- Ingress
- Persistent Volumes

## Notes

Update domains, secrets, and storage classes before production deployment.
