# Prometheus

***Prometheus is a time series database system for event monitoring and alerting. It records metrics using an HTTP pull model, supporting high dimensionality through key-value label pairs, flexible queries, and real-time alerting***

* https://github.com/prometheus/prometheus
* https://prometheus.io/docs/prometheus/latest/getting_started/

## Getting started with Docker

```bash
docker compose up -d
docker compose ps
```

Browse metrics:
* http://localhost:9100/metrics
* http://localhost:9091/metrics
* http://localhost:9093/metrics
* http://localhost:9090/metrics


## Queries with PromQL

The average amount of CPU time spent in system mode, per second, over the last minute (in seconds) ([execute](http://localhost:9090/graph?g0.range_input=1h&g0.expr=rate(node_cpu_seconds_total%7Bmode%3D%22system%22%7D%5B1m%5D)&g0.tab=1))
```
rate(node_cpu_seconds_total{mode="system"}[1m])
```

The filesystem space available to non-root users (in bytes) ([execute](http://localhost:9090/graph?g0.range_input=1h&g0.expr=node_filesystem_avail_bytes&g0.tab=1))
```
node_filesystem_avail_bytes	
```

The average network traffic received, per second, over the last minute (in bytes) ([execute](http://localhost:9090/graph?g0.range_input=1h&g0.expr=rate(node_network_receive_bytes_total%5B1m%5D)&g0.tab=1))
```
rate(node_network_receive_bytes_total[1m])	
```

## Metric injection with [Prometheus Pushgateway](https://github.com/prometheus/pushgateway)

```bash
echo "some_metric 3.14" | curl --data-binary @- http://pushgateway.example.org:9091/metrics/job/some_job
```

```bash
cat <<EOF | curl --data-binary @- http://localhost:9091/metrics/job/some_job/instance/some_instance
some_metric{label="val1"} 42
another_metric 2398.283
EOF
```

Check http://localhost:9091/metrics

```
...
another_metric{instance="some_instance",job="some_job"} 2398.283
...
some_metric{instance="",job="some_job"} 3.14
some_metric{instance="some_instance",job="some_job",label="val1"} 42
```


Query the API for build information
```bash
curl -X GET http://localhost:9091/api/v1/status | jq
```

Query the API for pushed metric families
```bash
curl -X GET http://localhost:9091/api/v1/metrics | jq
```


```bash
curl -X DELETE http://localhost:9091/metrics/job/some_job/instance/some_instance
```

Check http://localhost:9091/metrics


## Promtool

TODO

* https://prometheus.io/docs/prometheus/latest/command-line/promtool/
* https://hub.docker.com/r/mbenabda/promtool/

## Grafana dashboard

TODO
* https://prometheus.io/docs/visualization/grafana/
* https://grafana.com/docs/grafana-cloud/send-data/metrics/metrics-prometheus/prometheus-config-examples/docker-compose-linux/

## OpenTelemetry

* https://prometheus.io/docs/guides/opentelemetry/