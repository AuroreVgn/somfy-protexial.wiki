La centrale peut être sollicitée régulièrement par l’intégration. Cette page regroupe plusieurs stratégies permettant de réduire ces sollicitations selon vos besoins.

> [!TIP]
> Pour les versions récentes de l’intégration, **l’intervalle de rafraîchissement dynamique** est généralement la solution la plus simple : il permet de conserver l’intégration chargée tout en adaptant la fréquence des requêtes.

## Genèse
L’alimentation secteur ne sert que pour l’alimentation du module Ethernet et le test de coupure secteur, pas pour alimenter la centrale.

## Modifications matérielles 

Plusieurs propositions ont été émise sur le forum HACF : 

* [hexa7](https://forum.hacf.fr/u/hexa7) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/188) et [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/191)

* [csercl](https://forum.hacf.fr/u/csercl/summary) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/366) et [là](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/369) validé par [Rom1G21](https://forum.hacf.fr/u/rom1g21/summary) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/370)
* [dubido38](https://forum.hacf.fr/u/dubido38) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/410)

## Modifications logicielles

> [!TIP]
> Tous les identifiants d'entités doivent être remplacés par les vôtres.

### Avec un intervalle de rafraîchissement court (60 secondes par exemple)
Mentionnée par Emma dans ce ([post sur HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/186)). Elle est basée sur [Spook](https://spook.boo/) ([GitHub](https://github.com/frenck/spook)) et permet de faire plusieurs automatisations qui permettent de désactiver (_= pas d'actualisation de l'état, pas de consommation de piles_) et activer l'intégration (_= actualisation de l'état_) à loisir.

-  pour **activer l'alarme** : je clique sur un bouton, Spook active l'intégration `Somfy Protexial`, on attend 30 sec, l'alarme est armée en mode absence, on attend à nouveau 30 sec et une notif de contrôle, avec l'état de l'alarme, est envoyée sur mon téléphone.
- pour **désactiver l'alarme** : je clique sur un bouton, l'alarme est désarmée, on attend 30 sec, Spook désactive l'intégration `Somfy Protexial`, on attend à nouveau 30 sec et une notif de contrôle est envoyée sur mon téléphone.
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

Le seul inconvénient de cette solution est qu'on n'a pas l'état des piles et autres éventuels défauts avant d'activer l'alarme.   
- pour **activer/désactiver l'intégration** : tous les mercredis à 18h, Spook active l'intégration `Somfy Protexial`, on attend 5 min, une notif de contrôle, avec l'état des piles (et autres défauts), est envoyée sur mon téléphone, on attend 30 sec, puis Spook désactive l'intégration `Somfy Protexial`. 

Il est tout à fait possible de remplacer le déclenchement hebdomadaire par un bouton d'activation / désactivation ou de la séparer en deux pour avoir une activation et une désactivation.

### Avec un intervalle de rafraîchissement variable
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

Autre idée suggérée par [dubido38](https://forum.hacf.fr/u/dubido38/summary) [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/368).

### Sans rafraîchissement
- pour **activer l'alarme** : je clique sur un bouton, l'alarme est activée, un rafraîchissement manuel est fait, l'alarme est vue comme armée.
- pour **s'assurer du rafraîchissement des données quand l'alarme est activée** : quand l'alarme est armée et tant qu'elle l'est (boucle while), faire un rafraîchissement manuel, attendre 60 secondes

Le problème de cette automatisation est qu'elle ne se déclenchera qu'une fois, lors de l'armement de l'alarme.
- pour **s'assurer du rafraîchissement des données quand l'alarme est activée** : toutes les 60 sec, si l'alarme est armée, faire un rafraîchissement manuel

- pour **désactiver l'alarme** : je clique sur un bouton, l'alarme est désactivée, un rafraîchissement manuel est fait, l'alarme est vue comme désarmée.
   

Pour toutes les automatisations, il est possible d'ajouter des notifications (critiques ou non), de remplacer les boutons virtuels par des boutons physiques (qui deviennent des télécommandes), de modifier les délais d'attente, ...

---

📡 [Entités et fonctionnalités](Entites-et-fonctionnalites) · ⏸️ [Pause et maintenance](Pause-et-maintenance-des-elements) · ⬅️ [Accueil](Home)