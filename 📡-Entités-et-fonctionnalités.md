Cette page donne une vue d’ensemble des principales entités exposées par l’intégration. Les identifiants exacts peuvent varier selon le nom attribué aux appareils dans Home Assistant.

## 🚨 Alarme et pilotage

| Entité | Description | Version |
| --- | --- | --- |
| `alarm_control_panel.alarme` | Modes `armed_away`, `armed_home`, `armed_night` et désarmement | 1.2.4 |
| `cover.volets` | Ouverture, fermeture et arrêt. Pas de contrôle de position | 1.2.4 |
| `light.lumieres` | Allumage / extinction. L’état est maintenu par l’intégration | 1.2.4 |

## 🩺 État global et diagnostics

| Entité | Description | Version |
| --- | --- | --- |
| `binary_sensor.batterie` | État agrégé des batteries des éléments | 1.2.4 |
| `binary_sensor.boitier` | État du boîtier | 1.2.4 |
| `binary_sensor.communication_radio` | État de la communication radio | 1.2.4 |
| `binary_sensor.communication_gsm` | État de la communication GSM | 1.2.4 |
| `binary_sensor.mouvement_detecte` | Détection de mouvement | 1.2.4 |
| `binary_sensor.porte_ou_fenetre` | État d’ouverture d’une porte ou fenêtre | 1.2.4 |
| `binary_sensor.camera` | État de connexion de la caméra | 1.2.4 |
| `sensor.signal_gsm_5` | Puissance du signal GSM sur 5 | 1.2.6 |
| `sensor.operateur_gsma` | Opérateur GSM | 1.2.6 |
| `sensor.alarme_derniere_sync` | Dernière synchronisation avec l’alarme | 2.0.7 |
| `sensor.date_et_heure_de_la_centrale` | Dernière date et heure lues dans la centrale | 2.1.x |
| `sensor.journal_des_evenements` | Dernier événement + 10 événements récents dans `events` | 2.2.0 |

## 🧩 Éléments individuels

Les équipements de la centrale peuvent être représentés individuellement : détecteurs d’ouverture, détecteurs de mouvement, détecteurs avec prise d’images, sirènes, claviers, télécommandes, badges, etc.

Selon le type d’élément, les attributs peuvent indiquer :

- 🔋 l’état de la batterie ;
- 📡 la liaison avec la centrale ;
- ⚠️ un défaut ;
- 🛡️ l’arrachement / autoprotection ;
- 🚪 l’état d’ouverture ;
- ⏸️ l’état de pause.

| Entité / modèle | Équipement | Attributs principaux | Version |
| --- | --- | --- | --- |
| `binary_sensor.do_ouvt_xxx` | Ouverture de porte | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 |
| `binary_sensor.do_vitre_ouvt_xxx` | Fenêtre / bris de vitre | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 |
| `binary_sensor.do_gar_xxx` | Porte de garage | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 |
| `binary_sensor.dm_image_mvt_xxx` | Mouvement avec prise d’images | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.dm_mvt_xxx` | Détecteur de mouvement | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.tr_tel_xxx` | Centrale / transmetteur | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.clavier_clv_xxx` | Clavier | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.cl_lcd_clv_xxx` | Clavier LCD | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.sir_ext_xxx` | Sirène extérieure | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.sir_int_xxx` | Sirène intérieure | batterie, liaison, erreur, arrachement, pause | 2.0.0 |
| `binary_sensor.d_fumee_fumee_xxx` | Détecteur de fumée | batterie, liaison, erreur, pause | 2.0.0 |
| `binary_sensor.tc_multi_tlcmd_xxx` | Télécommande multicanaux | liaison, pause | 2.0.0 |
| `binary_sensor.tc_4_tlcmd_xxx` | Télécommande alarme multizones | liaison, pause | 2.0.0 |
| `binary_sensor.badge_bdg_axxx` | Badge | liaison, pause | 2.0.0 |

> [!TIP]
> Ces attributs sont visibles dans **Détails** dans Home Assistant et peuvent être utilisés dans les cartes Lovelace et les automatisations.

## 🔘 Boutons

| Entité | Description | Version |
| --- | --- | --- |
| `button.reinitialiser_defaut_alarme` | Réinitialise les défauts d’alarme (mouvement, ouverture, arrachement) | 2.0.7 |
| `button.reinitialiser_defaut_liaison_radio` | Réinitialise les défauts de liaison radio | 2.0.7 |
| `button.reinitialiser_defaut_piles` | Réinitialise les défauts de piles | 2.0.7 |
| `button.refresh` | Force une actualisation manuelle | 2.0.13 |
| `button.lire_la_date_et_l_heure_de_la_centrale` | Lit la date et l’heure de la centrale | 2.1.x |
| `button.synchroniser_la_date_et_l_heure` | Synchronise la centrale avec l’heure locale de Home Assistant | 2.1.x |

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

Lorsque la centrale les expose et que le compte Installateur est configuré, l’intégration peut proposer :

| Entité | Description | Paramètre Somfy |
| --- | --- | --- |
| `number.temporisation_d_entree` | Temporisation d’entrée, de 1 à 60 secondes | `tempoentree` |
| `switch.ding_dong_sur_sirene_interieure` | DING DONG sur la sirène intérieure | `kiela` |
| `switch.bip_sonore_sur_le_transmetteur` | Bip sonore sur le transmetteur | `bipontransmiter` |
| `select.niveau_des_bips_sonores_des_sirenes` | Niveau des bips : Faible, Moyen ou Fort | `biplevel` |
| `select.niveau_de_sonnerie_des_sirenes` | Niveau de sonnerie : Faible, Moyen ou Fort | `sirenlevel` |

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
