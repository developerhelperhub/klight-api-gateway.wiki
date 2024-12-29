#### Redis Server configuration
Klight API gateway provides to configure the redis server in the YAML configuration file.

```yaml
redis:
  host: 127.0.0.1
  port: 6379
  connection_timeout: 1000
  pool_idle_timeout: 10000
  pool_size: 100
```

