# PR14 — Prometheus + Grafana

Мониторинг Ubuntu VM с помощью Docker Compose.

## Компоненты

- Prometheus — сбор метрик.
- Grafana — визуализация.
- Node Exporter — метрики Ubuntu.
- cAdvisor — метрики Docker.
- monitoring-demo — контейнер для нагрузки.

## Запуск

cd ~/monitoring
sudo docker compose up -d
sudo docker compose ps

## Доступ с Mac

ssh -i ~/.ssh/devops_vm -N \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 \
  devops@192.168.56.3

Prometheus: http://127.0.0.1:9090
Grafana: http://127.0.0.1:3000

Данные сохраняются в именованных Docker volumes.
