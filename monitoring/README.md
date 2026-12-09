# Мониторинг учебной VM

Docker Engine с Compose V2 запускает Prometheus, Grafana, Node Exporter, cAdvisor и отдельный контейнер `monitoring-demo`. Команды выполняются на учебной VM из этого каталога.

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

Для просмотра с управляющего узла пробросьте порты только на loopback.

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.101
```

Проверьте `http://127.0.0.1:9090/targets`. Откройте Grafana на `http://127.0.0.1:3000`, смените начальный пароль и импортируйте `dashboard.json` с источником Prometheus. Данные Prometheus и настройки Grafana хранятся в именованных томах. Команда `docker compose down` сохраняет тома.
