# Aplicación NestJS y MongoDB en Kubernetes con Helm

Proyecto del bootcamp DevOps Engineer de EducaciónIT. Lleva una aplicación NestJS con base de datos MongoDB a Docker, Docker Compose, Kubernetes y un chart de Helm.

La aplicación es el proyecto inicial de NestJS conectado a MongoDB. El foco está en el despliegue.

## Qué incluye

- `Dockerfile` en varias etapas, que ejecuta la aplicación con un usuario sin privilegios
- `docker-compose.yaml` para levantar la aplicación y la base de datos en local
- Manifiestos de Kubernetes: deployments, services y volumen persistente para MongoDB
- `educacionit-chart/`: chart de Helm con imagen, réplicas, puertos y base de datos configurables en `values.yaml`

## Cómo usarlo

Con Docker Compose:

```bash
docker compose up --build
```

La aplicación queda en http://localhost:3000.

Con Helm, en un clúster de Kubernetes:

```bash
helm install educacionit ./educacionit-chart
kubectl get pods
kubectl port-forward service/educacionit-app 3000:3000
```

> Las contraseñas del repositorio son de ejemplo. En un entorno real deben ir en un Secret de Kubernetes.

## Tecnologías

Kubernetes, Helm, Docker, Docker Compose, NestJS, MongoDB
