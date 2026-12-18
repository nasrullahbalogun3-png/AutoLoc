# AutoLoc Application Monitoring

## 1. Overview
Prometheus and Grafana were configured to monitor the AutoLoc Spring Boot application.

## 2. Prometheus Configuration
Prometheus was configured to scrape application metrics from the Spring Boot Actuator Prometheus endpoint.

- Application target: `host.docker.internal:8080`
- Metrics endpoint: `/actuator/prometheus`
- Configuration file: `monitoring/prometheus.yml`

## 3. Grafana Configuration
Grafana was connected to Prometheus as its data source. The connection was tested successfully.

## 4. Monitoring Dashboard
An AutoLoc Application Monitoring dashboard was created and imported into Grafana.

The dashboard includes:
- JVM Memory Usage
- Process CPU Usage
- HTTP Requests per Second
- Live JVM Threads

## 5. Running the Monitoring Services

Start the monitoring services:

```bash
docker compose up -d
```

Access the services:

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

## 6. Verification
The following checks were completed:

- Prometheus successfully retrieved application metrics.
- Grafana successfully connected to Prometheus.
- JVM memory metrics were displayed.
- CPU usage metrics were queried and visualized.
- The monitoring dashboard was saved.

## 7. Conclusion
Prometheus and Grafana monitoring were successfully configured for the AutoLoc application, providing visibility into application performance and JVM metrics.