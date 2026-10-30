## Rechargement automatique si l'intégration (et donc l'alarme) devient indisponible

Certaines vielles centrales capricieuses (ie. les versions 600/2008) devient parfois indisponibles malgré plusieurs mécanismes de protection mis en place.

Cette automatisation ne redémarre pas la carte IP Somfy. Elle recharge uniquement l'intégration Home Assistant, ce qui recrée son client et relance l'initialisation.

Si la carte IP est réellement bloquée, ce rechargement peut échouer. L'automatisation pourra alors réessayer après un nouveau délai de 5 minutes, à condition que l'entité ait quitté puis retrouvé l'état unavailable.

```yaml
alias: "Somfy - Rechargement automatique si indisponible"
description: >-
  Recharge l'intégration Somfy Protexial si l'alarme
  reste indisponible pendant 5 minutes.
triggers:
  - trigger: state
    entity_id: alarm_control_panel.alarme
    to: "unavailable"
    for:
      minutes: 5

actions:
  - action: homeassistant.reload_config_entry
    target:
      entity_id: alarm_control_panel.alarme

mode: single
```

## Changement d'heure

Certaines vielles centrales capricieuses (ie. les versions 600/2008) ne semblent pas forcément changer d'heure toute seule. Cette automatisation nécessite d'avoir renseigné le code `Installateur` dans les paramètres de l'intégration.

```yaml
alias: Resynchroniser l'heure de l'alarme Somfy après le changement d'heure
description: >-
  Appuie sur le bouton de synchronisation de l'alarme Somfy à 04:00, le dernier dimanche de mars et d'octobre.
triggers:
  - trigger: time
    at: "04:00:00"
    weekday:
      - sun
conditions:
  - condition: template
    value_template: >
      {{
        now().month in [3, 10]
        and now().day >= 25
      }}

actions:
  - action: button.press
    target:
      entity_id: button.synchroniser_la_date_et_l_heure_somfy_alarme

mode: single
```