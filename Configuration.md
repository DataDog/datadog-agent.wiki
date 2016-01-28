### Plugins

- Previous yaml files are still valid
- conf.d.d:
```/etc/datadog-agent/datadog.conf
/etc/datadog-agent/conf.d/postgres.yaml
/etc/datadog-agent/conf.d/postgres/1.yaml
/etc/datadog-agent/conf.d/postgres/2.yaml => one instance only directly the hashmap
/etc/datadog-agent/conf.d/cpu/1.yaml
```
- let's kill init_config ?

- Add env variables templating
- Service discovery is ported

### Agent conf
- No need for backward compatibility with datadog.conf (if we change the name to be more consistent)
- Use toml ? https://github.com/toml-lang/toml
