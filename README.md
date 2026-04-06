# Grafana + prometeus + node exporter
### **Исходный конфиг взял у [него](https://github.com/digitalstudium/grafana-docker-stack)**

Я добавил директории в которых хранятся файлы, которые не потеряются при удалении контейнера.
```
version: "3.9"
services:
  grafana:
  #  user: (472:472) # <== сюда прописываете uid/pid пользователя от чьего имени будут сохрансяться файлы, 
    image: grafana/grafana:8.5.3-ubuntu
    ports:
      - "3000:3000"
    volumes:
      - /home/monitoring/grafana/data:/var/lib/grafana # <== Первый путь. Измените на угодный вам, но помните, что в таком случае нужно выдавать права доступа для нужных вам директорий на хостовой машине.
      - /home/monitoring/grafana/configs:/etc/grafana 
    networks: # <== По аналогии
      - monitoring
    restart: unless-stopped


  prometheus:
   #user: (65534:65534) # <== По аналогии
    image: prom/prometheus:v2.36.0
    ports:
      - "9090:9090"
    volumes:
      - /home/monitoring/prom/data:/prometheus # <== По аналогии
      - /home/monitoring/prom/configs:/etc/prometheus # <== По аналогии
    networks:
      - monitoring
    restart: unless-stopped


  node-exporter:
    image: prom/node-exporter:v1.3.1
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro # <== Если нужно собирать системные метрики, то здесь ничего не нужно изменять
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude'
      - '^/(sys|proc|dev|host|etc|rootfs/var/lib/docker/containers|rootfs/var/lib/docker/overlay2|rootfs/run/docker/netns|rootfs/var/lib/docker/aufs)($$|/)'
    networks:
      - monitoring
    restart: unless-stopped

networks: # <== сеть в котором работают все эти контейнеры. В дальнейшем можно добавить в эту сеть другие контейнеры.
  monitoring:
    driver: bridge
```
`user:` - эту строчку необязательно добавлять, так как поумолчанию контейнеры имеют эти uid, но если хотите можете изменить её (не забудьте прописать для директорий права.)

## Быстрый старт
После скачивания репозитория
1. Создание архитектуры
```
sudo mkdir -p /home/monitoring/grafana/{data,configs} /home/monitoring/prom/{data,configs}
sudo touch /home/monitoring/grafana/configs/grafana.ini /home/monitoring/prom/prometheus.yml
sudo chown -R 472:472 /home/monitoring/grafana
sudo chown -R 65534:65534 /home/monitoring/prom
```
2. Прописываем минимальный конфиг для Prometheus
```
sudo tee /home/monitoring/prom/configs/prometheus.yml <<EOF
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['node-exporter:9100']
EOF
```
3. Запуск (находясь в директории репозитория)
```
docker-compose up -d
```