Depuis la version **2.2.0**, l’intégration peut exposer le journal des événements de la centrale dans Home Assistant.

## Fonctionnement

Un sensor dédié contient :

- dans son **état** : le dernier événement connu ;
- dans l’attribut **`events`** : les événements récents avec leurs informations détaillées.

Les informations peuvent comprendre :

- la date ;
- l’heure ;
- le type d’événement ;
- l’élément concerné ;
- le code Somfy associé.

L’intégration expose les **10 événements les plus récents**.

## Actualisation

Le journal est lu avec le compte **Utilisateur** et en lecture seule.

Afin de limiter les requêtes vers la centrale, sa lecture est limitée à une fréquence maximale d’environ **5 minutes**.

En cas d’échec temporaire, les derniers événements connus sont conservés.

## Utilisations possibles

Le journal peut notamment servir à :

- retrouver rapidement le dernier événement ;
- afficher l’historique récent dans un dashboard ;
- compléter un diagnostic ;
- enrichir certaines automatisations.

> [!NOTE]
> Pour une détection d’intrusion en temps réel, utilisez d’abord les entités d’état et les détecteurs prévus à cet effet. Le journal constitue surtout une information complémentaire.

➡️ [Détection d’intrusions : comment faire ?](https://github.com/AuroreVgn/somfy-protexial/wiki/%F0%9F%9A%A8-D%C3%A9tection-d'intrusions,-comment-faire-%3F)

---

📡 [Entités et fonctionnalités](https://github.com/AuroreVgn/somfy-protexial/wiki/%F0%9F%93%A1-Entit%C3%A9s-et-fonctionnalit%C3%A9s) · ⬅️ [Accueil](https://github.com/AuroreVgn/somfy-protexial/wiki)
