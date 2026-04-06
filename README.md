# Grafana + prometeus + node exporter
**Данный конфиг взял у [него](https://github.com/digitalstudium/grafana-docker-stack)**
```
version: "3.9"
services:
  grafana:
  #  user: (№:№)
    image: grafana/grafana:8.5.3-ubuntu
    ports:
      - "3000:3000"
    volumes:
      - /home/monitoring/grafana/data:/var/lib/grafana
      - /home/monitoring/grafana/configs:/etc/grafana
    networks:
      - monitoring
    restart: unless-stopped


  prometheus:
    image: prom/prometheus:v2.36.0
    ports:
      - "9090:9090"
    volumes:
      - /home/monitoring/prom/data:/prometheus
      - /home/monitoring/prom/configs:/etc/prometheus
    networks:
      - monitoring
    restart: unless-stopped


  node-exporter:
    image: prom/node-exporter:v1.3.1
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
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

networks:
  monitoring:
    driver: bridge
```
