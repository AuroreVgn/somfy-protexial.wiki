## Rechargement automatique si l'intégration (et donc l'alarme) devient indisponible

Certaines vielles centrales capricieuses devient parfois indisponibles malgré plusieurs mécanismes de protection mis en place.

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

