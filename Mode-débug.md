Pour activer le mode débug de l'intégration avec les requêtes HTTP : 

Dans configuration.yaml
```
logger:
  default: warning

  logs:
    custom_components.somfy_protexial: debug
    aiohttp: debug
```