# OpenSearch + OpenSearch Dashboards + Fluentd (Local Demo)

Este repositorio contiene una configuración local con Docker Compose para practicar OpenSearch, OpenSearch Dashboards y Fluentd. Incluye instrucciones para levantar los servicios, cargar datos de ejemplo (índice `events`) y crear un dashboard con búsqueda facetada (faceted search). También explico cómo usar los logs recolectados por Fluentd para crear visualizaciones útiles.

---

## Estructura del repositorio (sugerida)
- docker-compose.yml          # Compose que levanta opensearch, dashboards, nginx, fluentd
![docker-compose](imagenes/5.png)
- default.conf                # config de nginx (para generar logs)
![Nginx](imagenes/1.png)
- fluent.conf                 # config de Fluentd (envía logs a OpenSearch)
![Fluent](imagenes/2.png)
- mapping_events.json         # mapping recomendado para índice `events`
![default](imagenes/3.png)
- bulk_events.ndjson          # datos de ejemplo en formato NDJSON (bulk)
- README.md                   # este archivo
- images/                     # capturas (añade aquí screenshots)
  - dashboard-overview.png
  - fluent-logs.png
  - visualize-bar.png

Ejemplo para incrustar una dashboard
![Dashboard overview](imagenes/7.png)

---

## Requisitos
- Docker y Docker Compose (Windows, macOS o Linux)
- Acceso a OpenSearch Dashboards en https://localhost:5601
- Credenciales por defecto usadas en este repo: admin / Null1234!
![run service](imagenes/4.png)

Notas sobre Windows PowerShell:
- Si ejecutas `curl` en PowerShell usa `curl.exe` para evitar alias a `Invoke-WebRequest`.
- Para pasar archivos a curl: --data-binary "@.\bulk_events.ndjson"
- El bulk NDJSON debe terminar con una nueva línea final. Si falta, añade:
  Add-Content .\bulk_events.ndjson ""

---

## Levantar el stack (Docker Compose)
En la carpeta donde está `docker-compose.yml` ejecuta:

1) Parar cualquier instancia previa:
- docker compose down

2) Levantar en background:
- docker compose up -d
![Docker compose](imagenes/6.png)

3) Ver logs y estado:
- docker ps
- docker logs -f opensearch-node1
- docker logs -f opensearch-dashboards

Comprobación rápida del cluster:
- curl.exe -k -u admin:Null1234! https://localhost:9200/ 

(deberías ver información del cluster; usa `-k` por certificado autofirmado)

---

## Cargar datos de ejemplo (Dev Tools o curl)

### Opción A — Usar Dev Tools (recomendado para UI)
1. Abre OpenSearch Dashboards: https://localhost:5601
2. Menu lateral → Dev Tools (Console).
3. Pega y ejecuta estos bloques en orden:

![Dev tools](imagenes/8.png)