# 🔗 Couplage Somfy Protexiom / Protexial avec d’autres systèmes

Il est tout à fait possible de coupler l’alarme Somfy, via son intégration Home Assistant, avec d’autres équipements eux-mêmes intégrés à Home Assistant : caméras, éclairages, volets, équipements Tuya, Netatmo, Reolink, etc.

Cela permet par exemple de déclencher des notifications, d’allumer un éclairage ou d’exécuter d’autres automatisations lorsqu’un événement est détecté par l’alarme.

## ⚠️ Limite concernant les sirènes Somfy

Il est **impossible de déclencher nativement la sirène** de l’alarme Somfy sans détection d’une anomalie par l’un de ses détecteurs. De même, l’intégration ne permet pas de simuler nativement une telle anomalie.

Une solution matérielle consistant à ajouter un interrupteur sur les fils de détection de l’arrachement de la centrale ou de la sirène a été évoquée [sur HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/324).

> [!CAUTION]
> Toute modification matérielle de la centrale ou de ses sirènes est réalisée sous votre responsabilité. Elle peut affecter la fiabilité ou le fonctionnement du système d’alarme.

## SOS depuis les équipements Somfy

L’**appui long sur le bouton ON d’une télécommande** ou la **saisie du code SOS sur le clavier de l’alarme** permet l’activation de la ou des sirènes.

Malgré les recherches effectuées, aucune méthode équivalente n’a été identifiée dans l’interface web de la centrale.

Une solution externe capable d’appuyer physiquement sur le bouton d’une télécommande pourrait éventuellement reproduire cette action, mais il ne s’agit pas d’une fonction native de l’intégration.

## Aller plus loin

Pour utiliser les événements Somfy dans des automatisations :

- 🚨 [Détection d’intrusions](Détection-d'intrusions,-comment-faire-?)
- 📜 [Journal des événements](Journal-des-événements)
- 📡 [Entités et fonctionnalités](Entités-et-fonctionnalités)

---

⬅️ [Retour à l’accueil](Home)