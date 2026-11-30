# Заметки

Простое Django-приложение с PostgreSQL с списком заметок, их созданием и удалением. Фронтенд на шаблонах Django.

## Запуск

```bash
docker compose up --build
```

Приложение доступно на http://localhost:8000

## Запуск в Kubernetes

В кластере должен быть доступен `StorageClass` `local-path`.

```bash
kubectl apply -f k8s.yaml
```

Манифест создаёт namespace `zhilin`, Deployment и Service для веб-приложения, а также headless Service и StatefulSet с PVC для PostgreSQL. Веб-приложение ходит в базу по DNS-имени `db`.

Проверить, что всё поднялось:

```bash
kubectl get all -n zhilin
```

Удалить всё созданное (вместе с namespace и PVC):

```bash
kubectl delete namespace zhilin
```