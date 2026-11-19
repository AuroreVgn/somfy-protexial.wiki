Cette page regroupe les impacts identifiés pour les centrales Somfy Protexial / Protexiom et les solutions possibles avec Home Assistant.

> [!IMPORTANT]
> L’objectif n’est pas de remplacer les fonctions de sécurité intrinsèques de la centrale, mais de conserver autant que possible les fonctions d’alerte, de consultation et d’automatisation autour de celle-ci.

## 📡 Arrêt de la 2G

Un projet d’arrêt national de la 2G est en cours.
Les alarmes Protexiom / Protexial équipées d’un module GSM reposent sur la 2G/GPRS pour leurs communications mobiles. Le module GPRS des Protexiom (`Firmware: 2013 (v10_14)`) est le `Telit GL865-DUAL`.

La disparition de la 2G affecte notamment l’envoi des SMS d’alerte de la centrale, qu’il s’agisse d’un défaut matériel ou d’une alerte d’intrusion.

| Type d’alerte | Rôle | Contournement possible | Après arrêt 2G |
| --- | --- | --- | :---: |
| 🛜 Test réseau cyclique | Vérifier périodiquement la présence du réseau GSM | Devient sans objet une fois la 2G arrêtée | — |
| 🔧 Défaut matériel | Piles, liaison radio, arrachement… | Notification Home Assistant ou Telegram | ✅ |
| 👣 Intrusion / mouvement / bris de vitre* | Signaler une anomalie et le capteur concerné | Notification **critique** Home Assistant | ✅ |
| 🏞️ Mouvement avec prise d’images* | Détection + images | Notification **critique** pour la détection ; récupération des images : voir plus bas | Mouvement : ✅  Images : ⚠️ |
| ⚡ Coupure secteur* | Détecter une coupure électrique | Notification si Home Assistant et le réseau restent alimentés, par exemple via onduleur | ✅ |
| 🔥💧 Incendie / inondation* | Alerte environnementale | Notification **critique** Home Assistant | ✅ |

\* nécessite les détecteurs correspondants.

## 🚨 Notifications / alertes critiques via Home Assistant

Une notification critique peut produire un son même lorsque le téléphone est en mode silencieux, selon le système, ses réglages et les autorisations accordées à l’application Home Assistant.

### Prérequis

- application Home Assistant installée sur les téléphones ou tablettes concernés
- sur iPhone : autoriser les **Alertes critiques** pour Home Assistant
- sur Android : vérifier les réglages de batterie et le canal de notification utilisé

### iPhone

Dans l’action de notification :

```yaml
data:
  push:
    sound:
      name: default
      critical: 1
      volume: 1
```

### Android

Exemple :

```yaml
data:
  ttl: 0
  priority: high
  channel: alarm_stream
```

> [!NOTE]
> Testé sur Pixel9Pro. Des variations existent pour les autres marques (Samsung, ...)

> [!TIP]
> Un exemple complet utilisant ces notifications est disponible dans **[Détection d’intrusions](Detection-intrusions)**.

---

## ☁️ Arrêt des serveurs alarmsomfy.eu

Ce sujet avait été évoqué sur HACS par une personne travaillant chez Somfy puis confirmé par d'autres membres ayant reçu le mail ci-dessous.

<img width="480" height="1111" alt="image" src="https://github.com/user-attachments/assets/9712d967-e9b7-4e8e-b261-1cdec78e4e38" />

L’intégration Home Assistant communique **localement** avec la centrale et ne dépend donc pas de `alarmsomfy.eu` pour son fonctionnement normal.

| Accès | Adresse utilisée | Identifiants | Serveurs Somfy nécessaires | Alternative | Fonctionnement local |
| --- | --- | --- | :---: | --- | :---: |
| Interface web de la centrale | Adresse IP locale | Profil + identifiant + code | Non | — | ✅ |
| Application Somfy en accès local* | Adresse IP locale | Utilisateur + identifiant + code | A priori non | Home Assistant | ✅ |
| Application Somfy via domaine distant* | `mondomaine.alarmsomfy.eu` | Utilisateur + identifiant + code | Oui | Home Assistant | ⚠️ |
| Consultation des images | Domaine `alarmsomfy.eu` | Compte + domaine + authentification | Oui | Voir ci-dessous | ⚠️ |
| Home Assistant via cette intégration | Adresse IP locale | Identifiant + code | Non | — | ✅ |

\* L’application historique peut également devenir indisponible sur les stores ou incompatible avec de futures versions d’iOS / Android.

## 🖼️ Récupération des images sans alarmsomfy.eu

Possible mais complexe ; nécessite la mise en place d'une infrastructure dédiée pour émuler le comportement de _alarmsomfy.eu_.

Il faut à minima : 
* la mise en place port mirroring pour capturer le trafic de l'alarme puis analyser ce trafic via Wireshark (pour récupérer certaines informations)
* un équipement pouvant faire serveur DNS, DHCP, FTP et web
* éventuellement, la mise en place de VLANs

> [!WARNING]
> Cette approche demande de **très bonnes connaissances réseau et système**. Elle n’est pas nécessaire au fonctionnement normal de l’intégration Home Assistant.

Si l'aventure vous tente n'hésitez pas à me contacter en ouvrant une issue sur [ce repos](https://github.com/AuroreVgn/somfy-protexial).

---

🔋 [Optimiser les piles de la centrale](Optimisation-duree-de-vie-des-piles) · 🚨 [Détection d’intrusions](Detection-intrusions) · ⬅️ [Accueil](Home)