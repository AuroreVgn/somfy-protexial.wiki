Cette page donne une vue d’ensemble des principales entités exposées par l’intégration. Les identifiants exacts peuvent varier selon le nom attribué aux appareils dans Home Assistant.

## 🚨 Alarme et pilotage

| Type | Fonction |
| --- | --- |
| `alarm_control_panel` | Armement en absence, présence et nuit ; désarmement |
| `cover` | Pilotage des volets lorsque la centrale les expose |
| `light` | Pilotage des lumières lorsque la centrale les expose |

## 🩺 État global et diagnostics

L’intégration expose notamment des informations agrégées concernant :

- les batteries ;
- le boîtier / l’autoprotection ;
- la communication radio ;
- la communication GSM ;
- les mouvements ;
- les portes et fenêtres ;
- les caméras ;
- le niveau et l’opérateur GSM ;
- la dernière synchronisation.

## 🧩 Éléments individuels

Les équipements de la centrale peuvent être représentés individuellement : détecteurs d’ouverture, détecteurs de mouvement, détecteurs avec prise d’images, sirènes, claviers, télécommandes, badges, etc.

Selon le type d’élément, les attributs peuvent indiquer :

- 🔋 l’état de la batterie ;
- 📡 la liaison avec la centrale ;
- ⚠️ un défaut ;
- 🛡️ l’arrachement / autoprotection ;
- 🚪 l’état d’ouverture ;
- ⏸️ l’état de pause.

Ces attributs sont visibles dans **Détails** dans Home Assistant et peuvent être utilisés dans des cartes ou des automatisations.

## 🔘 Boutons

Selon la centrale et la version de l’intégration, des boutons permettent notamment :

- de réinitialiser les défauts d’alarme ;
- de réinitialiser les défauts de liaison radio ;
- de réinitialiser les défauts de piles ;
- de forcer une actualisation manuelle ;
- de lire la date et l’heure de la centrale ;
- de synchroniser la date et l’heure de la centrale.

## 🔄 Intervalle de rafraîchissement dynamique

Une entité `number` permet d’adapter la fréquence d’interrogation de la centrale.

Valeurs typiques :

| Valeur | Effet |
| ---: | --- |
| `0` | désactive le rafraîchissement automatique |
| `30` | toutes les 30 secondes |
| `3600` | toutes les heures |
| `86400` | toutes les 24 heures |

La valeur choisie est conservée après un rechargement de l’intégration ou un redémarrage de Home Assistant.

➡️ [Exemple d’automatisation pour optimiser les piles](Optimisation-de-la-durée-de-vie-des-piles-de-la-Centrale#avec-un-intervalle-de-rafraîchissement-variable)

## ⏸️ Pause / réactivation des éléments

Lorsque les identifiants **Installateur** sont configurés, l’intégration peut créer un switch `(PAUSE)` pour les éléments compatibles.

➡️ [Documentation dédiée](Pause-et-maintenance-des-éléments)

## ⚙️ Paramètres généraux de la centrale

Lorsque la centrale les expose et que le compte Installateur est configuré, l’intégration peut proposer des réglages tels que :

- temporisation d’entrée ;
- DING DONG sur sirène intérieure ;
- bip sonore du transmetteur ;
- niveau des bips ;
- niveau de sonnerie des sirènes.

> [!IMPORTANT]
> Les entités ne sont créées que si le paramètre correspondant est disponible sur votre centrale.

## 🕐 Date et heure de la centrale

Deux actions permettent, selon la compatibilité de la centrale :

- de lire la date et l’heure réellement enregistrées ;
- de les synchroniser avec la date et l’heure locales de Home Assistant.

## 📜 Journal des événements

Depuis la version 2.2.0, un sensor expose les événements récents de la centrale.

➡️ [Journal des événements](Journal-des-événements)

---

🎨 [Dashboard](Dashboard) · 🔋 [Optimisation des piles](Optimisation-de-la-durée-de-vie-des-piles-de-la-Centrale) · ⬅️ [Accueil](Home)
