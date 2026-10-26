L’intégration prend en charge plusieurs générations de centrales **Somfy Protexial, Protexiom et Protexial IO**.

## Modèles ayant fait l’objet de retours

| Modèle | Version | Fonctionnement | Pause des éléments |
| --- | --- | :---: | :---: |
| Protexial IO | `2013 (v10_13)` | ✅ | ✅ |
| Protexiom 5000 | `2013 (v10_3)` | ✅ | — |
| Protexiom 600 | `2008` | ✅ | ✅ |
| Protexial | `2013 (v10_13)` | ✅ | — |
| Protexial | `2013 (v10_14)` | ✅ | ✅ |
| Protexial | `2013 (v10_15)` | ✅ | ✅ |
| Protexial | `2010 (v7_9)` | ✅ | — |
| Protexial | `2010 (v8_1)` | ✅ | — |
| Protexial | `2008` | ✅ | — |

> [!NOTE]
> L’absence d’un modèle dans ce tableau ne signifie pas qu’il est incompatible. Cela signifie simplement qu’aucun retour suffisamment précis n’a encore été ajouté.

**PAUSE des éléments :** la coche verte confirme notamment sa validation sur **Protexial 2013 (`v10_15`)**. Cette commande nécessite les identifiants **Installateur** configurés dans l’intégration ; la simple consultation des capteurs binaires ne les nécessite pas. La centrale elle-même ne possède pas de commutateur PAUSE individuel.

➡️ [Pause et maintenance des éléments](Pause-et-maintenance-des-elements)

## 🌍 Langues de l'interface web Somfy

Depuis la version `2.2.1`, l'intégration détecte automatiquement la langue de l'interface web utilisée par la centrale.

| Langue | Préfixe Somfy | État |
| --- | --- | --- |
| 🇫🇷 Français | `/fr/` | ✅ Testé |
| 🇩🇪 Allemand | `/de/` | ✅ Testé |
| 🇬🇧 Anglais | `/gb/` | ✅ Testé |
| 🇪🇸 Espagnol | `/sp/` | ✅ Testé |
| 🇮🇹 Italien | `/it/` | ✅ Testé |
| 🇳🇱 Néerlandais | `/nl/` | ✅ Testé |

Les six interfaces ont été testées sur une **Somfy Protexial IO 2013 — firmware v10_14**.

> [!NOTE]
> La langue de l'interface web de la centrale et la langue de Home Assistant sont indépendantes.
>
> Par exemple, une centrale configurée en allemand peut être utilisée avec Home Assistant configuré en français.

### Anciennes générations

Le support d'une **Protexial ©2010 — firmware v7_9 — interface allemande** est actuellement en cours de validation.
Les retours concernant d'autres générations ou langues d'interface sont les bienvenus.

## Identifier la génération de sa centrale

L’année ou la génération de l’interface apparaît généralement en bas des pages de l’interface web Somfy.

Certaines centrales exposent également leur version via une URL de type :

```text
http://ADRESSE_IP/cfg/vers
```

ou, si un port personnalisé est utilisé :

```text
http://ADRESSE_IP:PORT/cfg/vers
```

## Pourquoi les générations sont-elles importantes ?

Selon la génération, les chemins des pages web, l’encodage et certaines fonctions disponibles peuvent varier. L’intégration contient plusieurs mécanismes de détection et de fallback pour prendre en charge ces différences.

## Votre centrale fonctionne mais n’est pas listée ?

Votre retour est précieux. Indiquez idéalement :

- le modèle exact ;
- l’année / version affichée par l’interface ;
- les fonctions testées ;
- si la pause des éléments fonctionne ;
- les éventuelles particularités constatées.

💬 [Forum HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589) · 🐛 [Issues GitHub](https://github.com/AuroreVgn/somfy-protexial/issues)

---

⬅️ [Retour à l’accueil](Home)