## Introduction

La centrale peut être sollicitée régulièrement par l’intégration. Cette page regroupe plusieurs stratégies permettant de réduire ces sollicitations selon vos besoins.

> [!TIP]\
> Pour les versions récentes de l’intégration, **les intervalles de rafraîchissement dynamiques** sont généralement la solution la plus simple : l’intégration reste chargée tout en adaptant automatiquement la fréquence des requêtes selon que l’alarme est activée ou désactivée.

## Genèse

L’alimentation secteur ne sert que pour l’alimentation du module Ethernet et le test de coupure secteur, pas pour alimenter la centrale.

## Modifications matérielles 

Plusieurs propositions ont été émise sur le forum HACF : 

* [hexa7](https://forum.hacf.fr/u/hexa7) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/188) et [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/191)

* [csercl](https://forum.hacf.fr/u/csercl/summary) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/366) et [là](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/369) validé par [Rom1G21](https://forum.hacf.fr/u/rom1g21/summary) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/370)
* [dubido38](https://forum.hacf.fr/u/dubido38) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/410)

## Modifications logicielles

> [!TIP]\
> Tous les identifiants d'entités utilisés dans les exemples doivent être remplacés par les vôtres.


### Avec des intervalles de rafraîchissement variables (v2.2.10)

Depuis le version `2.2.10` de l'intégration, deux entités `number` permettent de configurer séparément la fréquence de rafraîchissement lorsque l'alarme est activée ou désactivée.

| État de l'alarme                        | Intervalle par défaut     |
| --------------------------------------- | ------------------------- |
| Activée (au moins une zone armée)       | 60 secondes               |
| Désactivée (toutes les zones désarmées) | 900 secondes (15 minutes) |

L'intégration bascule automatiquement entre ces deux intervalles en fonction de l'état des zones de la centrale.

Chaque intervalle peut être configuré indépendamment, depuis l'interface Home Assistant ou au moyen d'une automatisation.

Les valeurs sont comprises entre `0` et `86 400` secondes (24 heures).

- `0` : désactive le rafraîchissement automatique pour l'état correspondant. Le bouton de rafraîchissement manuel reste utilisable.
- `60` : rafraîchissement toutes les minutes.
- `900` : rafraîchissement toutes les 15 minutes.
- `3600` : rafraîchissement toutes les heures.
- `86400` : rafraîchissement toutes les 24 heures.

Les valeurs configurées lors de la mise en place de l'intégration servent de valeurs initiales. Toute modification ultérieure depuis les entités `number` est conservée après un rechargement de l'intégration ou un redémarrage de Home Assistant.

> [!CAUTION]
> Un armement ou un désarmement effectué depuis Home Assistant est pris en compte immédiatement.
>
> En revanche, si l'alarme est armée en dehors de Home Assistant (clavier, télécommande ou presque-feu-application Somfy) alors qu'elle était désarmée, le changement ne sera détecté qu'au prochain rafraîchissement, au plus tard après l'intervalle configuré pour l'alarme désactivée. Le bouton **Actualiser les données** permet également de forcer cette détection.

Cette solution permet par exemple de conserver un rafraîchissement relativement fréquent lorsque l'alarme est activée, tout en espaçant les sollicitations lorsqu'elle est désactivée.


### Sans rafraîchissement automatique

Il est également possible de désactiver le rafraîchissement automatique en configurant les intervalles à `0`, puis de s'appuyer uniquement sur des rafraîchissements manuels déclenchés par des automatisations.

Quelques exemples :

- **Pour activer l'alarme** : cliquer sur un bouton pour armer l'alarme, puis déclencher un rafraîchissement manuel afin que Home Assistant récupère son nouvel état.
- **Pour actualiser les données lorsque l'alarme est activée** : créer une automatisation qui effectue un rafraîchissement manuel toutes les 60 secondes tant que l'alarme est armée.
- **Pour désactiver l'alarme** : cliquer sur un bouton pour désarmer l'alarme, puis déclencher un rafraîchissement manuel afin que Home Assistant récupère son nouvel état.

Une autre possibilité consiste à utiliser une boucle `while` déclenchée lors de l'armement. Attention toutefois : une automatisation déclenchée uniquement par le changement d'état de l'alarme ne se relancera pas spontanément si elle s'arrête.

Cette méthode nécessite donc de bien gérer les déclenchements et les conditions d'arrêt des automatisations.

Pour toutes ces automatisations, il est possible d'ajouter des notifications (critiques ou non), de remplacer les boutons virtuels par des boutons physiques (qui deviennent des télécommandes), de modifier les délais d'attente, etc.


### Pour les versions < 2.2.10
#### Avec un intervalle de rafraîchissement court (60 secondes par exemple)

Cette solution, mentionnée par Emma dans ce [post sur HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/186), s'appuie sur [Spook](https://spook.boo/) ([GitHub](https://github.com/frenck/spook)).

Elle permet de créer des automatisations qui activent ou désactivent l'intégration selon les besoins :

- **Pour activer l'alarme** : un bouton déclenche l'activation de l'intégration `Somfy Protexial`. Après 30 secondes, l'alarme est armée dans le mode choisi. Une nouvelle attente de 30 secondes permet ensuite d'envoyer une notification de contrôle indiquant l'état de l'alarme.
- **Pour désactiver l'alarme** : un bouton déclenche le désarmement de l'alarme. Après 30 secondes, l'intégration `Somfy Protexial` est désactivée. Une nouvelle attente de 30 secondes permet ensuite d'envoyer une notification de contrôle.

Les automatisations d'armement HOME et AWAY présentées ci-dessous illustrent ce fonctionnement.

```yaml
alias: ALM - Activation HOME
description: "Activation HOME après load de l'intégration"
triggers:
  - trigger: state
    entity_id:
      - input_button.alm_activation_mode_home
conditions:
  - condition: state
    entity_id: binary_sensor.centrale
    state:
      - unavailable
      - unknown
actions:
  - action: homeassistant.enable_config_entry
    metadata: {}
    data:
      config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
  - delay:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
  - action: alarm_control_panel.alarm_arm_home
    metadata: {}
    target:
      device_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
    data:
      code: "0000"
  - delay:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
  - action: notify.mobile_app_tel
    metadata: {}
    data:
      title: Alarme en route - Mode "Home"
      message: |-
        Alarme en route - Mode "Home"
        Etat : {{ states('alarm_control_panel.alarme') }}
mode: single
```

```yaml
alias: ALM - Activation AWAY
description: "Activation AWAY après load de l'intégration"
triggers:
  - trigger: state
    entity_id:
      - input_button.alm_activation_mode_away
conditions:
  - condition: state
    entity_id: binary_sensor.centrale
    state:
      - unavailable
      - unknown
actions:
  - action: homeassistant.enable_config_entry
    metadata: {}
    data:
      config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
  - delay:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
  - action: alarm_control_panel.alarm_arm_away
    metadata: {}
    target:
      device_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
    data:
      code: "0000"
  - delay:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
  - action: notify.mobile_app_tel
    metadata: {}
    data:
      title: Alarme en route - Mode "Away"
      message: |-
        Alarme en route - Mode "Away"
        Etat : {{ states('alarm_control_panel.alarme') }}
mode: single
```


Le principal inconvénient de cette solution est que les états des piles et les éventuels défauts ne sont plus disponibles tant que l'intégration est désactivée.

Il est donc possible de prévoir une activation périodique de l'intégration, par exemple une fois par semaine :
1. Activer l'intégration
2. Attendre quelques minutes pour récupérer les informations
3. Envoyer une notification récapitulative avec l'état des piles et les éventuels défauts
4. Désactiver à nouveau l'intégration

Il est tout à fait possible de remplacer le déclenchement hebdomadaire par un bouton d'activation / désactivation ou de la séparer en deux pour avoir une activation et une désactivation.

#### Avec un intervalle de rafraîchissement variable
L’intervalle de rafraîchissement est également disponible sous la forme d’une entité `number`. Sa valeur peut être modifiée directement depuis l’interface ou par une automatisation afin d’adapter dynamiquement la fréquence d’interrogation de la centrale pour limiter sa consommation de piles.
La valeur définie lors de la configuration de l’intégration est utilisée comme valeur initiale. Toute modification effectuée ensuite via l’entité est conservée après un rechargement de l’intégration ou un redémarrage de Home Assistant.

À l’instar de la valeur configurée lors de mise en place de l'intégration, elle peut être comprise entre 0 et 86 400 secondes (24 h).
* 0 : désactive le rafraîchissement automatique ; le bouton de rafraîchissement manuel reste utilisable.
* 30 : rafraîchissement toutes les 30 secondes.
* 3600 : rafraîchissement toutes les heures.
* 86400 : rafraîchissement toutes les 24 heures.

Cette entité permet par exemple d’utiliser une fréquence de rafraîchissement plus élevée lorsque l’alarme est activée et de la réduire lorsqu’elle est désactivée, afin de limiter les sollicitations de l’interface web de la centrale. 

```yaml
alias: Somfy - Adapter le refresh
triggers:
  - trigger: state
    entity_id: alarm_control_panel.alarme

actions:
  - choose:
      - conditions:
          - condition: template
            value_template: >
              {{ states('alarm_control_panel.alarme')
                 in ['armed_away', 'armed_home', 'armed_night'] }}
        sequence:
          - action: number.set_value
            target:
              entity_id: number.somfy_protexial_intervalle_actualisation
            data:
              value: 30
    default:
      - action: number.set_value
        target:
          entity_id: number.somfy_protexial_intervalle_actualisation
        data:
          value: 3600
```


---

📡 Entités et fonctionnalités · ⏸️ Pause et maintenance · ⬅️ Accueil