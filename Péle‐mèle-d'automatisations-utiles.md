> [!TIP]
> Tous les identifiants d'entités doivent être remplacés par les vôtres.

## Remplacement des piles de la centrale
Afin d'éviter tout risque de plantage de la centrale, voici deux automatisations qui permettent d'opérer sereinement le remplacement des piles de la centrale.
Il faut avoir au préalable créé une entée (helper) 'Interrupteur' ('Toogle') et installé [Spook](https://spook.boo/) ([GitHub](https://github.com/frenck/spook)).

```yaml
alias: Remplacement piles centrale - Début
description: Ouverture mémoire avec confirmation du bip
triggers:
  - trigger: state
    entity_id: input_boolean.somfy_remplacement_piles_centrale
    to: 'on'
conditions: []
actions:
  - repeat:
      sequence:
        - action: button.press
          target:
            entity_id: button.somfy_ouvrir_memoire
        - delay: '00:00:30'
          enabled: true
        - action: notify.mobile_app_tel
          data:
            title: 🔧 Alarme - Remplacement piles centrale
            message: >-
              La centrale doit avoir émis un bip. Confirme si tu l'as entendu,
              sinon réessaie. Ne retire pas les piles sans confirmation.
            data:
              tag: somfy_maintenance
              actions:
                - action: SOMFY_BIP_CONFIRME
                  title: ✅ Confirmer le bip
                - action: SOMFY_BIP_REESSAYER
                  title: 🔄 Réessayer
        - wait_for_trigger:
            - trigger: event
              event_type: mobile_app_notification_action
              event_data:
                action: SOMFY_BIP_CONFIRME
            - trigger: event
              event_type: mobile_app_notification_action
              event_data:
                action: SOMFY_BIP_REESSAYER
          timeout:
            hours: 0
            minutes: 5
            seconds: 0
            milliseconds: 0
          continue_on_timeout: false
      until:
        - condition: template
          value_template: |-
            {{ wait.trigger is not none
               and wait.trigger.event.data.action
               == 'SOMFY_BIP_CONFIRME' }}
  - action: homeassistant.disable_config_entry
    data:
      config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
    enabled: true
  - action: notify.mobile_app_tel
    data:
      title: 🔧 Alarme - Remplacement piles centrale
      message: |-
        Bip confirmé. 
        Intégration Somfy désactivée. 
        Tu peux maintenant remplacer les piles. Tu as 5 minutes !
        État de l'alarme : {{ states('alarm_control_panel.alarme') }}
mode: restart

```

```yaml
alias: Remplacement piles centrale - Fin
description: ''
triggers:
  - trigger: state
    entity_id:
      - input_boolean.somfy_remplacement_piles_centrale
    to:
      - 'off'
conditions: []
actions:
  - action: homeassistant.enable_config_entry
    data:
      config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
    enabled: true
  - delay:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
  - action: nnotify.mobile_app_tel
    data:
      title: 🔧 Alarme - Remplacement piles centrale - terminé
      message: |-
        Intégration Somfy activée. 
        État de l'alarme : {{ states('alarm_control_panel.alarme') }}
mode: restart
```

## Rechargement automatique si l'intégration (et donc l'alarme) devient indisponible
Certaines centrales (ie. les versions 600/2008) deviennent parfois indisponibles malgré plusieurs mécanismes de protection mis en place.

```yaml
alias: "Somfy - Rechargement automatique si indisponible"
description: >-
  Recharge l'intégration Somfy Protexial si l'alarme reste indisponible pendant 5 minutes.
triggers:
  - trigger: state
    entity_id: alarm_control_panel.alarme
    to: "unavailable"
    for:
      minutes: 5

actions:
  - action: homeassistant.reload_config_entry
    target:
      entity_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ

mode: single
```

> [!WARNING]
> Cette automatisation ne redémarre pas la carte IP Somfy. Elle recharge uniquement l'intégration Home Assistant, ce qui recrée son client et relance l'initialisation.
>
> Si la carte IP est réellement bloquée, ce rechargement peut échouer. L'automatisation pourra alors réessayer après un nouveau délai de 5 minutes, à condition que l'entité ait quitté puis retrouvé l'état unavailable.

## Arrêt / relance de l'intégration automatiquement lors d'un (re)démarrage de Home Assistant
Certaines centrales (ie. les versions 600/2008) conservent la session HTTP ouverte lors de l'arrêt de Home Assistant impliquant l'indisponibilité de l'intégration. 
Merci à [@csercl](https://forum.hacf.fr/u/csercl/summary) pour le partage.

> [!NOTE]
> Nécessite l'installation de [Spook](https://spook.boo/) ([GitHub](https://github.com/frenck/spook)).

```yaml
alias: Système - Gestion cycle de vie Alarme Somfy
description: >-
  Active l'intégration Somfy au démarrage de Home Assistant avec attente dynamique et la désactive à l'extinction.
triggers:
  - trigger: homeassistant
    event: start
    id: demarrage_ha
  - trigger: homeassistant
    event: shutdown
    id: arret_ha
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: demarrage_ha
        sequence:
          - action: homeassistant.enable_config_entry
            data:
              config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
          - wait_for_trigger:
              - trigger: template
                value_template: >-
                  {{ states('alarm_control_panel.alarme_somfy_alarme') not in
                  ['unavailable', 'unknown'] }}
            timeout:
              seconds: 30
            continue_on_timeout: true
          - if:
              - condition: template
                value_template: '{{ not wait.completed }}'
            then:
              - action: script.spt_envoi_notifications
                metadata: {}
                data:
                  titre: Alerte
                  message: L'alarme Somfy n'a pas redémarré
                  destinataire: tous
      - conditions:
          - condition: trigger
            id: arret_ha
        sequence:
          - action: homeassistant.disable_config_entry
            data:
              config_entry_id: ABCDEFGHIJKLMNOPQRSTUVWXYZ
mode: single
```

## Changement d'heure
Certaines centrales ne semblent pas forcément changer d'heure toutes seules. Merci à [@csercl](https://forum.hacf.fr/u/csercl/summary) pour le partage.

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

> [!WARNING]
> Cette automatisation nécessite d'avoir renseigné le code `Installateur` dans les paramètres de l'intégration.

---

⬅️ [Retour à l’accueil](Home)