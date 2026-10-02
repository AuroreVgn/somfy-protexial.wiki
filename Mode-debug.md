Le mode débug permet d’obtenir des informations détaillées lorsque l’intégration ne se comporte pas comme prévu.

> [!WARNING]
> Les logs de débogage peuvent contenir des informations techniques sur votre installation. **Relisez-les avant de les publier** dans une Issue ou sur un forum et masquez toute information sensible.

## Activer les logs

Ajoutez ceci dans votre fichier `configuration.yaml` :

```yaml
logger:
  default: warning
  logs:
    custom_components.somfy_protexial: debug
    aiohttp: debug
```

Redémarrez ensuite Home Assistant pour appliquer la configuration.

## Où consulter les logs ?

Dans Home Assistant :

**Paramètres → Système → Journaux**

Reproduisez ensuite le problème afin que les lignes correspondantes apparaissent dans le journal.

> [!TIP]
> Pour un problème de connexion, de détection de centrale ou de requête HTTP, fournissez les lignes entourant l’erreur ainsi que le modèle et la génération de votre centrale.

## Après le diagnostic

Une fois le problème identifié, pensez à retirer ou désactiver les logs très détaillés afin d’éviter de remplir inutilement le journal.

---

❓ [FAQ & dépannage](FAQ-et-depannage) · 🐛 [Issues GitHub](https://github.com/AuroreVgn/somfy-protexial/issues) · ⬅️ [Accueil](Home)
