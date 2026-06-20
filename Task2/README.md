# Задание 2

## Кластер

```bash
k3d cluster create architecture-insuretech --servers 1 --agents 1 --wait
kubectl config use-context k3d-architecture-insuretech
```

Тег `.sig` из задания является тегом подписи. В Deployment используется запускаемый digest манифеста `linux/amd64` для этого же образа.

## HPA по памяти

```bash
kubectl apply -f Task2/00-namespace.yaml
kubectl apply -f Task2/01-deployment.yaml
kubectl apply -f Task2/02-service.yaml
kubectl apply -f Task2/03-hpa-memory.yaml
kubectl -n insuretech-task2 get hpa,pods
```

## Prometheus и HPA по RPS

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install prometheus prometheus-community/prometheus -n monitoring --create-namespace -f Task2/04-prometheus-values.yaml
helm upgrade --install prometheus-adapter prometheus-community/prometheus-adapter -n monitoring -f Task2/05-prometheus-adapter-values.yaml
kubectl -n insuretech-task2 delete hpa scaletestapp-memory
kubectl apply -f Task2/06-hpa-rps.yaml
kubectl -n insuretech-task2 get hpa,pods
```

## Нагрузка

```bash
kubectl -n insuretech-task2 run load-generator --image=busybox:1.36 --restart=Never -- /bin/sh -c 'while true; do for i in $(seq 1 80); do wget -q -O- http://scaletestapp.insuretech-task2.svc.cluster.local/ >/dev/null & done; wait; sleep 1; done'
kubectl -n insuretech-task2 get hpa,pods -w
kubectl -n insuretech-task2 delete pod load-generator
```

Вариант с Locust:

```bash
kubectl -n insuretech-task2 port-forward svc/scaletestapp 8080:80
locust -H http://localhost:8080 -f Task2/locustfile.py
```
