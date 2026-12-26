# Ejercicio opcional Módulo 3: despliegue en Kubernetes

`app.yaml` define:

- **ConfigMap** `procesador-config`: variables `LOG_LEVEL` y `DB_ENDPOINT` (valor de ejemplo).
- **Deployment** `procesador`: 3 réplicas de Nginx (placeholder), con probes de readiness y liveness, requests y limits (QoS `Burstable`).
- **Service** `procesador`: tipo `ClusterIP`, para comunicación interna.

## Requisito

Un clúster de Kubernetes activo (probado con Docker Desktop) y `kubectl`.

## Aplicar

```bash
kubectl apply -f app.yaml
kubectl rollout status deployment/procesador
```

## Verificar

```bash
# 3 pods en Running y READY 1/1
kubectl get pods -l app=procesador

# El Service encontró las 3 IP
kubectl get endpointslices -l kubernetes.io/service-name=procesador

# Las variables del ConfigMap llegaron al contenedor
kubectl exec deploy/procesador -- printenv LOG_LEVEL DB_ENDPOINT

# Acceso desde el equipo: abrir http://localhost:8080
kubectl port-forward service/procesador 8080:80
```

## Probar la autorrecuperación

```bash
kubectl delete pod NOMBRE_DEL_POD
kubectl get pods -l app=procesador
```

## Limpiar

```bash
kubectl delete -f app.yaml
```
