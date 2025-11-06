### install

```bash
pip install -r requirements.txt
```

### setup opentelemetry

```bash
opentelemetry-bootstrap --a install
```

### run

```bash
export OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED=true opentelemetry-instrument --traces_exporter console --metrics_exporter console --logs_exporter console --service_name dice-service uvicorn main:app
```

### jaeger tracing

```bash
docker run --rm -e COLLECTOR_ZIPKIN_HOST_PORT=:9411 -p 16686:16686 -p 4317:4317 -p 4318:4318 -p 9411:9411 jaegertracing/all-in-one:latest
```

`Jaeger UI:` http://localhost:16686/search

1. to export into jaeger ui:

```bash
pip install opentelemetry-exporter-otlp-proto-grpc
```

## run with jaeger exporter

```bash
opentelemetry-instrument --service_name roll-dice uvicorn main:app
```
