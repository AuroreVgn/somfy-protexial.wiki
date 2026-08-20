## Définition
Une intrusion correspond au défaut **d'un détecteur agrégé** et **d'un détecteur du même type**, c'est-à-dire soit :

* à une détection d'ouverture / bris de vitres > `binary_sensor.porte_ou_fenetre` = `ON` et `binary_sensor.do_vitre_ma_piece` = `Problème`+ attribut `door` = `open`
* à une détection de mouvement > `binary_sensor.mouvement_detecte` = `ON` et `binary_sensor.dm_mvt` = `Problème` + attribut `house` = `domestic fault/intrusion`

suivi ou non de **l'arrachement** d'un capteur voir de la centrale (attribut `tamper`= `open/ripped off`) > condition facultative

lorsque **l'alarme est armée** en `mode Absence` ou en `mode Présence` ou en `mode Nuit` une intrusion provoque un passage à l'état **Declenché** / **Triggered**.

Si ces conditions ci-dessus sont réunies alors on est dans le cas d'une intrusion et il faut émettre une notification voir une [alerte critique](https://github.com/AuroreVgn/somfy-protexial/wiki/Arr%C3%AAt-de-la-2G-et-des-serveurs-alarmsomfy.eu-%E2%80%90-%C3%A9tude-d'impact-et-solution#notifications--alertes-critiques-via-home-assistant).

## Automatisation (exemple)
### Détection de mouvement
```
alias: Mouvement détecté
description: ''
triggers:
  - type: motion
    device_id: **id du binary sensor global de détection de mouvement**
    entity_id: **id de l'intégration Protexial**
    domain: binary_sensor
    trigger: device
  - trigger: state
    entity_id:
      - binary_sensor.mouvement
    to:
      - 'on'
conditions:
  - condition: or
    conditions:
      - condition: device
        device_id: **id de l'intégration Protexial**
        domain: alarm_control_panel
        entity_id: **id de du panneau de contrôle de l'alarme**
        type: is_armed_away
        enabled: true
      - condition: device
        device_id: **id de l'intégration Protexial**
        domain: alarm_control_panel
        entity_id: **id de du panneau de contrôle de l'alarme**
        type: is_triggered
        enabled: true
    enabled: true
actions:
  - delay:
      hours: 0
      minutes: 0
      seconds: 2
      milliseconds: 0
  - if:
      - condition: or
        conditions:
          - condition: state
            entity_id: binary_sensor.dm_mvt_piece_1
            state: 'on'
          - condition: state
            entity_id: binary_sensor.dm_mvt_piece_2
            state: 'on'
    then:
      - action: notify.mobile_app_iphone
        data:
          title: ‼️ 🚨 🔔 Alarme {{ states('binary_sensor.mouvement') }}
          message: >-
            Mouvement détecté !
          data:
            push:
              sound:
                name: default
                critical: 1
                volume: 1
      - action: notify.mobile_app_android
        metadata: {}
        data:
          title: ‼️ 🚨 🔔 Alarme {{ states("binary_sensor.mouvement") }}
          message: >-
            Mouvement détecté !
          data:
            ttl: 0
            priority: high
            channel: alarm_stream
        enabled: true
mode: single
````

### Détection d'ouverture
````
alias: Ouverture détectée
description: ''
triggers:
  - type: opened
    device_id: **id du binary sensor global d'ouverture de mouvement**
    entity_id: **id de l'intégration Protexial**
    domain: binary_sensor
    trigger: device
    enabled: true
  - trigger: state
    entity_id:
      - binary_sensor.portes_ou_fenetres
    to:
      - 'on'
conditions:
  - condition: or
    conditions:
      - condition: device
        device_id: **id de l'intégration Protexial**
        domain: alarm_control_panel
        entity_id: **id de du panneau de contrôle de l'alarme**
        type: is_armed_home
      - condition: device
        device_id: **id de l'intégration Protexial**
        domain: alarm_control_panel
        entity_id: **id de du panneau de contrôle de l'alarme**
        type: is_armed_away
      - condition: device
        device_id: **id de l'intégration Protexial**
        domain: alarm_control_panel
        entity_id: **id de du panneau de contrôle de l'alarme**
        type: is_triggered
    enabled: true
actions:
  - delay:
      hours: 0
      minutes: 0
      seconds: 2
      milliseconds: 0
  - if:
      - condition: or
        conditions:
          - condition: state
            entity_id: binary_sensor.do_ouvt_piece1
            attribute: Door open
            state:
              - open
          - condition: state
            entity_id: binary_sensor.do_vitre_piece1
            attribute: Door open
            state: open
          - condition: state
            entity_id: binary_sensor.do_vitre_piece2
            state: open
            attribute: Door open
          - condition: state
            entity_id: binary_sensor.do_vitre_ouvt_salon
            attribute: Door open
            state: open
          - condition: state
            entity_id: binary_sensor.do_gar_garage
            attribute: Door open
            state: open
    then:
      - action: notify.mobile_iphone
        data:
          title: ‼️ 🚨 🔔 Alarme {{ states('binary_sensor.portes_ou_fenetres') }}
          message: >-
            Ouverture détectée !
          data:
            push:
              sound:
                name: default
                critical: 1
                volume: 1
      - action: notify.mobile_app_android
        metadata: {}
        data:
          title: ‼️ 🚨 🔔 Alarme {{ states("binary_sensor.portes_ou_fenetres") }}
          message: >-
            Ouverture détectée !
          data:
            ttl: 0
            priority: high
            channel: alarm_stream
        enabled: true
      - action: notify.mobile_app_moominpappa
        metadata: {}
        data:
          title: ‼️ 🚨 🔔 Alarme {{ states("binary_sensor.portes_ou_fenetres") }}
          message: >-
            Ouverture détectée ! Pour plus d'info, aller voir sur le Dashboard
            associé !
        enabled: true
mode: single
````