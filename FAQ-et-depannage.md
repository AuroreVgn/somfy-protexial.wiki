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

➡️ [Mode débug](Mode-debug)

## L’interface web de la centrale devient instable

Une fréquence d’interrogation trop élevée peut solliciter fortement l’ancienne interface web Somfy.

Évitez de choisir un intervalle inutilement court. Une fréquence variable permet d’interroger davantage la centrale lorsque l’alarme est armée et beaucoup moins lorsqu’elle est désarmée.

De plus, une interrogation trop régulière augmente la consommation des piles. En effet, l'alimentation électrique 220V de la centrale ne sert qu'à vérifier la coupure de courant et alimenter le module réseau (carte IP).
➡️ [Optimisation de la durée de vie des piles](Optimisation-duree-de-vie-des-piles)

## Ma centrale répond au `PING` mais l'intégration ne fonctionne plus et/ou je n'arrive plus à accéder à l'interface web

La centrale est dans un état batard. Cela se produit soit de manière aléatoire soit [lors du changement des piles de la centrale](https://github.com/AuroreVgn/somfy-protexial/wiki/P%C3%A9le%E2%80%90m%C3%A8le-d'automatisations-utiles#remplacement-des-piles-de-la-centrale).

La seule solution est alors de débrancher pendant quelques instants l'alimentation électrique de la carte IP (la seule pour ceux ayant une centrale sur piles). Pour sécuriser cette résolution, une prise connectée peut parfaitement faire l'affaire.


## Les switches `(PAUSE)` n’apparaissent pas

Ils nécessitent les identifiants **Installateur** et une centrale compatible.

➡️ [Pause et maintenance des éléments](Pause-et-maintenance-des-elements)

## Le code n’est pas demandé comme prévu

Vérifiez d’abord le comportement avec la carte native Home Assistant
`alarm_control_panel.alarme`.

Selon la configuration :

- aucun code configuré → aucun code demandé
- code + option « code requis pour l’armement » → code demandé à l’armement et au désarmement
- code sans cette option → code demandé uniquement au désarmement

Si cela fonctionne avec la carte native mais pas avec une carte custom, le problème vient probablement de la carte Lovelace et non de l’intégration.

➡️ [Voir les tests détaillés dans l’issue #27](https://github.com/AuroreVgn/somfy-protexial/issues/27#issuecomment-5954890305)

## Puis-je continuer à utiliser l’application Somfy ?

Cela dépend du mode d’accès utilisé et de la disponibilité des services historiques Somfy qui doivent être arrêtés en mars 2027. L’intégration Home Assistant, elle, communique localement avec la centrale.

➡️ [Arrêt de la 2G et des serveurs alarmsomfy.eu](Arret-2G-et-serveurs-Somfy)

## Puis-je déclencher directement les sirènes Somfy depuis Home Assistant ?

Aucune commande native de l’interface web permettant de déclencher directement la sirène sans événement d’alarme n’a été identifiée.

➡️ [Couplage avec d’autres systèmes](Couplage-avec-autres-systemes)

## Comment revenir à une ancienne version ?

➡️ [Télécharger une version précise de l’intégration](Telecharger-une-version-precise-de-integration)

## Ma centrale n’est pas dans la liste de compatibilité

Cela ne signifie pas nécessairement qu’elle est incompatible.

➡️ [Compatibilité des centrales](Compatibilite-des-centrales)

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
