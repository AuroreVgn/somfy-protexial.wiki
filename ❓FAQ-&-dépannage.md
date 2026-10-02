## Je n’arrive plus à ouvrir l’interface web Somfy

La centrale ne gère qu’une seule session utilisateur à la fois. Si l’intégration Home Assistant utilise déjà cette session, l’interface web peut refuser votre connexion.

**Solution :** désactivez temporairement l’intégration, utilisez l’interface web, puis réactivez-la.

## Les données ne se mettent plus à jour

Vérifiez d’abord :

1. que la centrale est joignable sur son adresse IP locale ;
2. que l’intégration est chargée ;
3. la valeur de l’entité d’intervalle de rafraîchissement ;
4. si cette valeur est `0`, utilisez le bouton d’actualisation manuelle ;
5. les journaux Home Assistant.

➡️ [Mode débug](Mode-débug)

## L’interface web de la centrale devient instable

Une fréquence d’interrogation trop élevée peut solliciter fortement l’ancienne interface web Somfy.

Évitez de choisir un intervalle inutilement court. Une fréquence variable permet d’interroger davantage la centrale lorsque l’alarme est armée et beaucoup moins lorsqu’elle est désarmée.

➡️ [Optimisation de la durée de vie des piles](Optimisation-de-la-durée-de-vie-des-piles-de-la-Centrale)

## Les switches `(PAUSE)` n’apparaissent pas

Ils nécessitent les identifiants **Installateur** et une centrale compatible.

➡️ [Pause et maintenance des éléments](Pause-et-maintenance-des-éléments)

## Le code n’est pas demandé comme prévu

Vérifiez d’abord le comportement avec la carte native Home Assistant
`alarm_control_panel.alarme`.

Selon la configuration :

- aucun code configuré → aucun code demandé ;
- code + option « code requis pour l’armement » → code demandé à l’armement et au désarmement ;
- code sans cette option → code demandé uniquement au désarmement.

Si cela fonctionne avec la carte native mais pas avec une carte custom, le problème vient probablement de la carte Lovelace et non de l’intégration.

➡️ [Voir les tests détaillés dans l’issue #27](https://github.com/AuroreVgn/somfy-protexial/issues/27#issuecomment-5954890305)

## Puis-je continuer à utiliser l’application Somfy ?

Cela dépend du mode d’accès utilisé et de la disponibilité des services historiques Somfy. L’intégration Home Assistant, elle, communique localement avec la centrale.

➡️ [Arrêt de la 2G et des serveurs alarmsomfy.eu](Arrêt-de-la-2G-et-des-serveurs-alarmsomfy.eu-‐-étude-d'impact-et-solution)

## Puis-je déclencher directement les sirènes Somfy depuis Home Assistant ?

Aucune commande native de l’interface web permettant de déclencher directement la sirène sans événement d’alarme n’a été identifiée.

➡️ [Couplage avec d’autres systèmes](Couplage-Somfy-Protexiom---Protexial-avec-d'autres-systèmes)

## Comment revenir à une ancienne version ?

➡️ [Télécharger une version précise de l’intégration](Télécharger-une-version-précise-de-l'intégration)

## Ma centrale n’est pas dans la liste de compatibilité

Cela ne signifie pas nécessairement qu’elle est incompatible.

➡️ [Compatibilité des centrales](Compatibilité-des-centrales)

## Que fournir dans une Issue ?

Idéalement :

- modèle et génération de la centrale ;
- version de Home Assistant ;
- version de l’intégration ;
- description précise du problème ;
- étapes pour le reproduire ;
- logs pertinents en ayant retiré les informations sensibles.

🐛 [Issues GitHub](https://github.com/AuroreVgn/somfy-protexial/issues)

---

⬅️ [Retour à l’accueil](Home)
