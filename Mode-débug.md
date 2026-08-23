Pour activer le mode débug de l'intégration avec les requêtes HTTP, ajouter dans configuration.yaml

```yaml
logger:
  default: warning

  logs:
    custom_components.somfy_protexial: debug
    aiohttp: debug
```