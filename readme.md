# install

```bash
pip install -r requirements.txt
```

# setup opentelemetry

```bash
opentelemetry-bootstrap --a install
```

# run

```bash
export OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED=true opentelemetry-instrument --traces_exporter console --metrics_exporter console --logs_exporter console --service_name dice-service uvicorn main:app
```
