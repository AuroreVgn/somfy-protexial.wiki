La mise en pause permet de désactiver temporairement certains éléments compatibles, par exemple pendant une opération de maintenance ou un changement de piles.

## Prérequis

Les identifiants **Installateur** doivent être renseignés dans la configuration de l’intégration.

Le pilotage normal de l’alarme continue d’utiliser le compte **Utilisateur**. Le compte Installateur n’est utilisé que lorsque la fonction concernée l’exige.

## Fonctionnement dans Home Assistant

Pour chaque élément compatible, l’intégration crée un switch `(PAUSE)` dans la catégorie **Diagnostic** de l’appareil.

- **ON** → élément actif
- **OFF** → élément en pause

Lors d’une mise en pause ou d’une réactivation, l’intégration utilise temporairement la session Installateur puis reconnecte le compte Utilisateur.

> [!IMPORTANT]
> La centrale Somfy n’accepte qu’une seule session simultanée. Évitez d’utiliser en parallèle l’interface web de la centrale pendant une opération réalisée par l’intégration.

## Compatibilité

Les pages utilisées par Somfy peuvent varier selon les générations de centrales. L’intégration prévoit plusieurs chemins de secours pour améliorer la compatibilité.

Si votre centrale est prise en charge mais que la pause échoue, ouvrez une Issue en indiquant :

- modèle et génération de la centrale ;
- version de l’intégration ;
- logs en mode débug ;
- comportement observé.

🐛 [Activer le mode débug](https://github.com/AuroreVgn/somfy-protexial/wiki/%F0%9F%90%9B-Mode-d%C3%A9bug) · [Ouvrir une Issue](https://github.com/AuroreVgn/somfy-protexial/issues)

---

📡 [Entités et fonctionnalités](https://github.com/AuroreVgn/somfy-protexial/wiki/%F0%9F%93%A1-Entit%C3%A9s-et-fonctionnalit%C3%A9s) · ⬅️ [Accueil](https://github.com/AuroreVgn/somfy-protexial/wiki)
