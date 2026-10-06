Plusieurs solutions permettent d’intégrer proprement la centrale Somfy dans un dashboard Home Assistant.

## 🛡️ Somfy Protexial Card

Une carte Lovelace dédiée permet d'afficher et de piloter l'intégration :

👉 https://github.com/developpeurbox/somfy-protexial-card

La carte est conçue pour prendre en charge plusieurs langues et utilise les attributs techniques stables fournis par l'intégration pour identifier automatiquement les équipements.

La langue affichée par la carte suit la langue de Home Assistant lorsqu'une traduction est disponible.

> [!TIP]
> Vérifiez la documentation et les releases de la carte pour connaître les versions de l’intégration prises en charge.

## Carte Mushroom avec les attributs des entités

Les détecteurs créés par l’intégration disposent de plusieurs attributs utiles : batterie, liaison radio, arrachement, ouverture, pause, etc.

Deux exemples sont disponibles :

- 🧩 [Carte complète à adapter selon le type de capteur](https://github.com/AuroreVgn/somfy-protexial/blob/main/assets/Template%20Home%20Assistant)
- 💬 [Carte simplifiée proposée par bernardducommun sur HACF](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/295)

Pour comprendre les entités et leurs attributs, consultez également **[Entités et fonctionnalités](Entites-et-fonctionnalites)**.

---

⬅️ [Retour à l’accueil](Home)
