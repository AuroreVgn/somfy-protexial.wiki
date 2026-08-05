## Arrêt de la 2G
Un projet d'arrêt national de la 2G est en cours. Les alarmes Protexiom/Protexial (comme beaucoup d'autres) ne fonctionnent qu'en 2G.

L'arrêt de la 2G implique de facto l'arrêt d'envoi des SMS d'alerte de l'alarme qu'ils s'agissent de ceux impliquant un défaut matériel ou une alerte d'intrusion.
Aucune autre alertes que les SMS ne sont émises par l'alarme même via l'application officiel Somfy.

| Type de SMS | Rôle | Contournement |
|-----------|-----------|-----------|
| test de réseau cyclique  | tous les x jours pour s'assurer de la présence de réseau | Inutile une fois la 2G coupée  |
| défaut matériel (pile, liaison, arrachement, ...) | présence d'un défaut ou de piles faibles | Notification Home Assistant ou autre (Telegram) | À priori non | Application Home Assistant  |
| intrusion | détection d'une intrusion (et via quel capteur) | Notification **critique** Home Assistant |
| mouvement, envoi d'image* | détection de mouvement et envoi des images | Notification **critique** Home Assistant pour le mouvement, la récupération des images ne sera pas possible directement** |
| environnement | coupure d'électricité (via centrale ou détecteur*) | Notification Home Assistant ou autre (Telegram) **si box Internet et Home Assistant ondulés** |
| environnement | incendie* ou inondation* | Notification **critique** Home Assistant |

*nécessite d'avoir les détecteurs correspondant

**voir tableau ci-dessous

## Arrêt des serveurs somfyalarm.eu
A priori Somfy aurait dans l'idée d'arrêter les serveurs somfyalarm.eu (info d'[unic](https://forum.hacf.fr/u/unic) sur [HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/222)).
Voici une étude d'impact.

| Accès | Adresse utilisée | Identifiants | Serveurs Somfy nécessaire | Autre moyen d'accès ou de pilotage | Résumé |
|-----------|-----------|-----------|-----------|-----------|----------|
| page web de la centrale  (navigateur web)  | adresse IP locale | Type d'utilisateur prédéfini (Installateur, Utilisateur ou Télésurveilleur) + identifiant (4 chiffres) + code (4 chiffres)  | Non |  | ✅ |
| Somfy (application smartphone) | adresse IP locale | Utilisateur + identifiant (4 chiffres) + code (4 chiffres)  | À priori non | Application Home Assistant  | ✅  |
| Somfy (application smartphone) | http://mondomaine.alarmsomfy.eu | Utilisateur + identifiant (4 chiffres) + code (4 chiffres)  | Oui | Application Home Assistant | ✅ |
| consultation d'images (navigateur ou application) | http://mondomaine.alarmsomfy.eu | Adresse mail + Identifiant (4 chiffres) + code (4 chiffres) + mondomaine + Captcha | Oui | À priori aucune | ➡️ |
| Home Assistant  (navigateur web et application smartphone) | adresse IP locale | Identifiant (4 chiffres) + code (4 chiffres)  | Non |  | ✅ |
