## Arrêt de la 2G
Un projet d'arrêt national de la 2G est en cours. Les alarmes Protexiom/Protexial (comme beaucoup d'autres) ne fonctionnent qu'en 2G.

L'arrêt de la 2G implique de facto l'arrêt d'envoi des SMS d'alerte de l'alarme qu'ils s'agissent de ceux impliquant un défaut matériel ou une alerte d'intrusion.
Aucune autre alertes que les SMS ne sont émises par l'alarme même via l'application officiel Somfy.

| Type de SMS | Rôle | Contournement | Restera fonctionnel |
|-----------|-----------|-----------|-----------|
| test de réseau cyclique 🛜  | tous les x jours pour s'assurer de la présence de réseau | Inutile une fois la 2G coupée  | Inutile |
| défaut matériel (pile, liaison, arrachement, ...) 🔧 | présence d'un défaut (ex: piles faibles) | Notification Home Assistant ou autre (Telegram) | À priori non | Application Home Assistant  | ✅ |
| intrusion*, mouvement*, bris de vitre* 👣| détection d'une anomalie (et via quel capteur) | Notification **critique** Home Assistant | ✅ |
| mouvement avec prise d'images* 🏞️| détection de mouvement et envoi des images | Notification **critique** Home Assistant pour le mouvement, la récupération des images ne sera pas possible directement** | ✅ |
| environnement ⚡️ | coupure d'électricité (via centrale ou détecteur*) | Notification Home Assistant ou autre (Telegram) **si box Internet et Home Assistant ondulés** | ✅ |
| environnement 🔥💧| incendie*  ou inondation* | Notification **critique** Home Assistant | ✅ |

*nécessite d'avoir les détecteurs correspondant

**voir tableau ci-dessous

### Notifications / alertes critiques via Home Assistant
Une notification critique est une notification qui quelque soit l'état du téléphone (hormis en mode avion), le fera sonner et vibrer. Cela peut être très utile en cas d'intrusion par exemple.
Ce mécanisme ne peut pas être reproduit pour des alertes Telegram générées par Home Assistant.

Pré-requis : 
* application Home Assistant installée sur les téléphones et tablettes concernés
* iPhone : Réglages > Notifications > Home Assistant > ✅ Sons, ✅ Écran verrouillé, ✅ Bannières, ✅ Alertes critiques
* Android : Paramètres > Applications > Home Assistant > Batterie > Illimitée ou Ne pas optimiser (pour éviter tout retard de réception)
* sur le serveur Home Assistant dans le service notification de l'automatisation concernée
  - pour iPhone, ✅ data et ajouter 
```yaml
push:
  sound:
    name: default
    critical: 1
    volume: 1
```
  - pour Android, ✅ data et ajouter 
```yaml
ttl: 0
priority: high
channel: alarm_stream
```


## Arrêt des serveurs somfyalarm.eu
A priori Somfy aurait dans l'idée d'arrêter les serveurs somfyalarm.eu (info d'[unic](https://forum.hacf.fr/u/unic) sur [HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/222)).
Cette information a été confirmée [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/339).
Voici une étude d'impact.

| Accès | Adresse utilisée | Identifiants | Serveurs Somfy nécessaire | Autre moyen d'accès ou de pilotage | Restera fonctionnel |
|-----------|-----------|-----------|-----------|-----------|----------|
| page web de la centrale  (navigateur web)  | adresse IP locale | Type d'utilisateur prédéfini (Installateur, Utilisateur ou Télésurveilleur) + identifiant (4 chiffres) + code (4 chiffres)  | Non |  | ✅ |
| Somfy (application smartphone)* | adresse IP locale | Utilisateur + identifiant (4 chiffres) + code (4 chiffres)  | À priori non | Application Home Assistant via [intégration](https://github.com/AuroreVgn/somfy-protexial)  | ✅  |
| Somfy (application smartphone)* | http://mondomaine.alarmsomfy.eu | Utilisateur + identifiant (4 chiffres) + code (4 chiffres)  | Oui | Application Home Assistant via [intégration](https://github.com/AuroreVgn/somfy-protexial) | ✅ |
| consultation d'images (navigateur ou application) | http://mondomaine.alarmsomfy.eu | Adresse mail + Identifiant (4 chiffres) + code (4 chiffres) + mondomaine + Captcha | Oui | À priori aucune | voir ci-dessous |
| Home Assistant via [intégration](https://github.com/AuroreVgn/somfy-protexial) (navigateur web et application smartphone) | adresse IP locale | Identifiant (4 chiffres) + code (4 chiffres)  | Non |  | ✅ |

*risque non nul que l'application soit retirée des stores Apple et Google et/ou incompatible avec les version futures d'iOS et d'Android


### Récupération des images SANS somfyalarm.eu
Possible mais complexe ; nécessite la mise en place d'une infrastructure dédiée pour émuler le comportement de _alarmsomfy.eu_.

Il faut à minima : 
* la mise en place port mirroring pour capturer le trafic de l'alarme puis analyser ce trafic via Wireshark (pour récupérer certaines informations)
* un équipement pouvant faire serveur DNS, DHCP, FTP et web
Éventuellement, la mise en place de VLANs.

Il faut donc de TRÈS BONNES CONNAISSANCES EN INFORMATIQUE (RÉSEAU ET SYSTÈME). Si l'aventure vous tente n'hésitez pas à me contacter en ouvrant une issue sur [ce repos](https://github.com/AuroreVgn/somfy-protexial).
