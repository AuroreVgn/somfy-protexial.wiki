> [!TIP]
> Les noms des entités peuvent varier d'une installation à l'autre. 


Cette page donne une vue d’ensemble des principales entités exposées par l’intégration. Les identifiants exacts peuvent varier selon le nom attribué aux appareils dans Home Assistant.

## 🚨 Alarme et pilotage

| Entité | Description | Version | Code installateur requis |
| --- | --- | --- | :---: |
| `alarm_control_panel.alarme` | Modes `armed_away`, `armed_home`, `armed_night` et désarmement | 1.2.4 | Non |
| `cover.volets` | Ouverture, fermeture et arrêt. Pas de contrôle de position | 1.2.4 | Non |
| `light.lumieres` | Allumage / extinction. L’état est maintenu par l’intégration | 1.2.4 | Non |

#### 🔐 Code d’armement et de désarmement

L’intégration permet trois comportements selon la configuration du code :

| Code configuré | Code requis pour l’armement | Comportement |
| --- | --- | --- |
| Non | Non | Aucun code demandé |
| Oui | Oui | Code demandé pour l’armement et le désarmement |
| Oui | Non | Code demandé uniquement pour le désarmement |

Les réglages se font depuis les options de l’intégration :

- **Code d’armement à 4 chiffres optionnel**
- **Code requis pour l’armement**

Exemples de comportement observés avec la carte Home Assistant native :

- sans code configuré : aucun code n’est demandé ;
- code configuré + option activée : code requis pour armer et désarmer ;
- code configuré + option désactivée : code requis uniquement pour désarmer.

> [!NOTE]
> Ces comportements ont été testés avec la carte native `alarm_control_panel.alarme` sur ordinateur et mobile.

> [!WARNING]
> Une carte Lovelace custom peut gérer différemment la demande de code. Si le comportement attendu n’est pas respecté, testez d’abord avec la carte native Home Assistant afin de déterminer si le problème vient de l’intégration ou de la carte personnalisée.

➡️ [Voir le test détaillé dans l’issue #27](https://github.com/AuroreVgn/somfy-protexial/issues/27#issuecomment-5954890305)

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

La **lecture des capteurs et de leurs attributs**, y compris l’état de pause, ne nécessite pas le code installateur. En revanche, **la commande PAUSE** (mise en pause ou réactivation) nécessite les identifiants Installateur configurés dans l’intégration, pour chaque élément compatible. La centrale / le transmetteur ne dispose pas de commutateur PAUSE.

Selon le type d’élément, les attributs peuvent indiquer :

- 🔋 l’état de la batterie
- 📡 la liaison avec la centrale
- ⚠️ un défaut
- 🛡️ l’arrachement / autoprotection
- 🚪 l’état d’ouverture
- ⏸️ l’état de pause

| Entité / modèle | Équipement | [Attributs](https://github.com/AuroreVgn/somfy-protexial/wiki/%C3%89l%C3%A9ments-d'alarme-compatibles#-informations-disponibles-par-%C3%A9quipement) | Version | Code installateur requis | PAUSE (code installateur requis) |
| --- | --- | --- | --- | :---: | :---: |
| `binary_sensor.do_ouvt_xxx` | Ouverture de porte | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.do_vitre_ouvt_xxx` | Fenêtre / bris de vitre | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.do_gar_xxx` | Porte de garage | batterie, liaison, erreur, arrachement, ouverture, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.dm_image_mvt_xxx` | Mouvement avec prise d’images | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.dm_mvt_xxx` | Détecteur de mouvement | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.tr_tel_xxx` | Centrale / transmetteur | batterie, liaison, erreur, arrachement | 2.0.0 | Non | Non disponible |
| `binary_sensor.clavier_clv_xxx` | Clavier | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.cl_lcd_clv_xxx` | Clavier LCD | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.sir_ext_xxx` | Sirène extérieure | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.sir_int_xxx` | Sirène intérieure | batterie, liaison, erreur, arrachement, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.d_fumee_fumee_xxx` | Détecteur de fumée | batterie, liaison, erreur, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.tc_multi_tlcmd_xxx` | Télécommande multicanaux | liaison, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.tc_4_tlcmd_xxx` | Télécommande alarme multizones | liaison, pause | 2.0.0 | Non | Oui, si compatible |
| `binary_sensor.badge_bdg_axxx` | Badge | liaison, pause | 2.0.0 | Non | Oui, si compatible |

> [!TIP]
> Ces attributs sont visibles dans **Détails** dans Home Assistant et peuvent être utilisés dans les cartes Lovelace et les automatisations.

### 🔒 Attributs techniques des éléments

Les capteurs de diagnostic des éléments peuvent notamment exposer les attributs suivants :

- `Battery`
- `Link`
- `House`
- `Tamper`
- `Door open`
- `Running`
- `Zone`

Ces noms sont volontairement conservés comme **clés techniques stables** et ne sont pas traduits en fonction de la langue de Home Assistant.

Cela garantit la compatibilité avec les automatisations, les templates et les cartes Lovelace qui utilisent ces attributs.

> [!IMPORTANT]
> Il est recommandé d'utiliser ces clés techniques dans les automatisations et templates plutôt que leur traduction affichée par une interface utilisateur.


## 🔘 Boutons

Les boutons **Ouverture de la mémoire** et **Fermeture de la mémoire** sont disponibles uniquement lorsque les identifiants Installateur sont configurés. Ils doivent être utilisés lorsque l’alarme est à l’arrêt.

| Entité | Description | Version | Code installateur requis |
| --- | --- | --- | :---: |
| `button.reinitialiser_defaut_alarme` | Réinitialise les défauts d’alarme (mouvement, ouverture, arrachement) | 2.0.7 | Non |
| `button.reinitialiser_defaut_liaison_radio` | Réinitialise les défauts de liaison radio | 2.0.7 | Non |
| `button.reinitialiser_defaut_piles` | Réinitialise les défauts de piles | 2.0.7 | Non |
| `button.refresh` | Force une actualisation manuelle | 2.0.13 | Non |
| `button.lire_la_date_et_l_heure_de_la_centrale` | Lit la date et l’heure de la centrale | 2.1.x | Oui |
| `button.synchroniser_la_date_et_l_heure` | Synchronise la centrale avec l’heure locale de Home Assistant | 2.1.x | Oui |
| `button.ouvrir_la_memoire` | Met la centrale en pause pendant 2 minutes pour faciliter sa maintenance. Si et seulement si l’action réussi la centrale émet un bip. Voir les automatisations dédiées [ici](https://github.com/AuroreVgn/somfy-protexial/wiki/P%C3%A9le%E2%80%90m%C3%A8le-d'automatisations-utiles#remplacement-des-piles-de-la-centrale). | 2.2.2 | Oui |
| `button.fermer_la_memoire` | Permet de sortir la centrale du mode pause. | 2.2.2 | Oui |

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

➡️ [Exemple d’automatisation pour optimiser les piles](Optimisation-duree-de-vie-des-piles#avec-un-intervalle-de-rafraîchissement-variable)

## ⏸️ Pause / réactivation des éléments

Lorsque les identifiants **Installateur** sont configurés, l’intégration peut créer un switch `(PAUSE)` pour les éléments compatibles. **Le code installateur est obligatoire pour utiliser ce commutateur**, mais pas pour lire le capteur binaire ou son attribut de pause. Le commutateur PAUSE n’est pas disponible pour la centrale.

| Commande | Code installateur requis |
| --- | :---: |
| PAUSE / réactivation de chaque élément compatible | **Oui** |

➡️ [Documentation dédiée](Pause-et-maintenance-des-elements)

## ⚙️ Paramètres généraux de la centrale

Lorsque la centrale les expose et que le compte Installateur est configuré, l’intégration peut proposer :

| Entité | Description | Paramètre Somfy | Code installateur requis |
| --- | --- | --- | :---: |
| `number.temporisation_d_entree` | Temporisation d’entrée, de 1 à 60 secondes | `tempoentree` | Oui |
| `switch.ding_dong_sur_sirene_interieure` | DING DONG sur la sirène intérieure | `kiela` | Oui |
| `switch.bip_sonore_sur_le_transmetteur` | Bip sonore sur le transmetteur | `bipontransmiter` | Oui |
| `select.niveau_des_bips_sonores_des_sirenes` | Niveau des bips : Faible, Moyen ou Fort | `biplevel` | Oui |
| `select.niveau_de_sonnerie_des_sirenes` | Niveau de sonnerie : Faible, Moyen ou Fort | `sirenlevel` | Oui |

> [!IMPORTANT]
> Les entités ne sont créées que si le paramètre correspondant est disponible sur votre centrale.

## 🕐 Date et heure de la centrale

Deux actions, **réservées aux installations disposant des identifiants Installateur**, permettent, selon la compatibilité de la centrale :

- de lire la date et l’heure réellement enregistrées ;
- de les synchroniser avec la date et l’heure locales de Home Assistant.

## 📜 Journal des événements

Depuis la version 2.2.0, un sensor expose les événements récents de la centrale.

➡️ [Journal des événements](Journal-des-evenements)

---

⬅️ [Retour à l’accueil](Home)
