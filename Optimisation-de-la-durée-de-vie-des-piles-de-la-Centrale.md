## Modifications matérielles 
Proposé par [hexa7](https://forum.hacf.fr/u/hexa7) sur HACF [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/188) et [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/191)

## Modifications logicielles

### 1) Avec un intervalle de rafraichissement court (60 secondes par exemple) :
Mentionnée par Emma dans ce [post sur HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/186)). Elle est basée sur [Spook](https://spook.boo/) ([GitHub](https://github.com/frenck/spook)) et permet de faire plusieurs automatisations qui permettent de désactiver (_= pas d'actualisation de l'état, 0 consommation de piles_) et activer l'intégration (_= actualisation de l'état_) à loisir.

-  pour **activer l'alarme** : je clique sur un bouton, Spook active l'intégration `Somfy Protexial`, on attend 30 sec, l'alarme est armée en mode absence, on attend à nouveau 30 sec et une notif de contrôle, avec l'état de l'alarme, est envoyée sur mon téléphone.
- pour **désactiver l'alarme** : je clique sur un bouton, l'alarme est désarmée, on attend 30 sec, Spook désactive l'intégration `Somfy Protexial`, on attend à nouveau 30 sec et une notif de contrôle est envoyée sur mon téléphone.
```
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

```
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

Le seul désavantage de cette solution est qu'on n'a pas l'état des piles et autres éventuels défaut avant d'activer l'alarme.   
- pour **activer/désactiver l'intégration** : tous les mercredis à 18h, Spook active l'intégration `Somfy Protexial`, on attend 5 min, une notif de contrôle, avec l'état des piles (et autres défauts), est envoyée sur mon téléphone, on attend 30 sec, puis Spook désactive l'intégration `Somfy Protexial`. 

Il est tout a fait possible de remplacer le déclenchement hebdomadaire par un bouton d'activation / désactivation ou de la séparer en deux pour avoir une activation et une désactivation.

   
### 2) Sans rafraichissement :
- pour **activer l'alarme** : je clique sur un bouton, l'alarme est activée, un le rafraichissement manuel est fait, l'alarme est vue comme armée.
- pour **s'assurer du rafraichissement des données quand l'alarme est activée** : quand l'alarme est armée et tant qu'elle l'est (boucle while), faire un rafraichissement manuel, attendre 60 secondes

Le problème de cette automatisation est qu'elle ne se déclenchera qu'une fois, lors de l'armement de l'alarme.
- pour **s'assurer du rafraichissement des données quand l'alarme est activée** : toutes les 60 sec, si l'alarme est armée faire un rafraichissement manuel

- pour **désactiver l'alarme** : je clique sur un bouton, l'alarme est désactivé, un le rafraichissement manuel est fait, l'alarme est vue comme désarmée.
   

Pour toutes les automatisations, il est possible d'ajouter des notifications (critiques ou non), de remplacer les boutons virtuels par des boutons physiques (qui deviennent des télécommandes), de modifier les délais d'attente, ...