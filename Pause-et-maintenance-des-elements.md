La mise en pause permet de désactiver temporairement certains éléments compatibles, par exemple pendant une opération de maintenance ou un changement de piles.

## Prérequis

Les identifiants **Installateur** (nom d’utilisateur et code / mot de passe installateur) doivent être renseignés dans la configuration de l’intégration pour disposer des commutateurs **PAUSE** et des boutons **Ouverture / Fermeture de la mémoire**. Sans ces identifiants, ces commandes ne sont pas créées.

**La lecture des capteurs binaires et de leur attribut de pause reste disponible sans code installateur.**

Le pilotage normal de l’alarme continue d’utiliser le compte **Utilisateur**. Le compte Installateur n’est utilisé que lorsque la fonction concernée l’exige.

## Fonctionnement dans Home Assistant

Pour chaque élément compatible, l’intégration crée un switch `(PAUSE)` dans la catégorie **Diagnostic** de l’appareil, **uniquement si les identifiants Installateur sont configurés**. Le commutateur sert à modifier l’état de pause ; la lecture de cet état dans le capteur binaire ne nécessite pas ces identifiants.

**La centrale / le transmetteur ne dispose pas de commutateur PAUSE individuel.**

- **ON** → élément actif
- **OFF** → élément en pause

Lors d’une mise en pause ou d’une réactivation, l’intégration utilise temporairement la session Installateur puis reconnecte le compte Utilisateur.

> [!IMPORTANT]
> La centrale Somfy n’accepte qu’une seule session simultanée. Évitez d’utiliser en parallèle l’interface web de la centrale pendant une opération réalisée par l’intégration.

## Ouverture et fermeture de la mémoire de la centrale

Depuis la version **2.2.2**, deux nouveaux boutons, **disponibles uniquement lorsque les identifiants Installateur sont configurés**, permettent de gérer la mise en pause de la centrale :

- **Ouverture de la mémoire** : met la centrale en pause pendant **2 minutes**, afin de faciliter les opérations de maintenance, notamment le remplacement des piles.
- **Fermeture de la mémoire** : permet de sortir la centrale du mode pause sans attendre la fin des 2 minutes.

**Ajout de nouveaux éléments :** l'ouverture de la mémoire permet également, au niveau de la centrale Somfy, d'ajouter de nouveaux éléments au système d'alarme. **Cette fonctionnalité d'ajout d'éléments n'est volontairement pas implémentée dans l'intégration Home Assistant, car elle a été jugée non pertinente.**

**Important :**
- Ces commandes doivent être utilisées lorsque l'alarme est à l'arrêt.
- Aucun état ouvert/fermé de la mémoire n'est disponible dans Home Assistant.
- Les boutons exécutent une commande ponctuelle et ne représentent pas l'état actuel de la centrale.
- La gestion de la mémoire de la centrale est distincte des commutateurs PAUSE des éléments compatibles.

## Compatibilité

La fonction **PAUSE des éléments** a notamment été validée sur **Protexial 2013 (`v10_15`)** : ✅. Voir également la page [Compatibilité des centrales](Compatibilite-des-centrales).

Les pages utilisées par Somfy peuvent varier selon les générations de centrales. L’intégration prévoit plusieurs chemins de secours pour améliorer la compatibilité.

Si votre centrale est prise en charge mais que la pause échoue, ouvrez une Issue en indiquant :

- modèle et génération de la centrale ;
- version de l’intégration ;
- logs en mode débug ;
- comportement observé.

🐛 [Activer le mode débug](Mode-debug) · [Ouvrir une Issue](https://github.com/AuroreVgn/somfy-protexial/issues)

---

📡 [Entités et fonctionnalités](Entites-et-fonctionnalites) · ⬅️ [Accueil](Home)