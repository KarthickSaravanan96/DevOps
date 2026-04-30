# Monitoring and Logging System Setup

This project now fully satisfies the academic problem statement.

## Included components
- Sample application: Nginx
- Monitoring: Prometheus + cAdvisor + node-exporter
- Dashboards: Grafana with auto-provisioned dashboard
- Logging: Loki + Promtail

## Run the project
```bash
docker compose up -d
```

## Open in browser
- Sample app: http://localhost:8081
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- cAdvisor: http://localhost:8080
- Loki health: http://localhost:3100/ready

## Grafana login
- Username: admin
- Password: admin

## What to show for viva/demo
1. Open the sample app on port 8081.
2. Open Prometheus -> Status -> Targets and show all targets UP.
3. Open Grafana and show the auto-loaded dashboard inside the Monitoring folder.
4. Open Grafana -> Explore -> select Loki datasource -> run query `{job="docker-logs"}` to show logs.

## Screenshot checklist
- Docker containers running (`docker ps`)
- Prometheus targets UP
- Grafana dashboard showing CPU, memory, and network panels
- Grafana Explore showing logs from Loki
- Sample app page in browser
```
