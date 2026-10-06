<img width="1300" alt="image" src="https://github.com/user-attachments/assets/3f5d97c9-420e-43ec-b94e-7f1cad68795e" />

Bienvenue dans la documentation complémentaire de l’intégration **Somfy Protexial & Protexiom pour Home Assistant**.

Ce Wiki regroupe les guides, exemples d’automatisations, solutions techniques et retours d’expérience permettant de continuer à utiliser ces centrales Somfy et de les intégrer durablement à Home Assistant.

[![GitHub Release](https://img.shields.io/github/v/release/AuroreVgn/somfy-protexial.svg?style=flat-square)](https://github.com/AuroreVgn/somfy-protexial/releases)
[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=flat-square)](https://github.com/AuroreVgn/somfy-protexial)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/aurorevgn)

> [!NOTE]
> Ce Wiki est principalement rédigé en français. Les traductions et contributions sont les bienvenues.

---

### 🧭 Accès rapide

| 🚀 Bien démarrer | 🏠 Utiliser Home Assistant | 🧰 Maintenance & dépannage |
| --- | --- | --- |
| [Installation et configuration](https://github.com/AuroreVgn/somfy-protexial#installation) | [Détection d’intrusions](Detection-intrusions) | [Mode débug](Mode-debug) |
| [Compatibilité des centrales](Compatibilite-des-centrales) | [Dashboard](Dashboard) | [Installer une version précise](Telecharger-une-version-precise-de-integration) |
| [Entités disponibles](Entites-et-fonctionnalites) | [Couplage avec d’autres systèmes](Couplage-avec-autres-systemes) | [FAQ & dépannage](FAQ-et-depannage) |

---

### ⭐ Guides essentiels

#### 📵 Anticiper la fin de la 2G et des services Somfy

L’un des objectifs principaux du projet est de permettre aux centrales Protexial et Protexiom de continuer à rendre service malgré l’évolution de l’écosystème Somfy.

➡️ **[Arrêt de la 2G et des serveurs alarmsomfy.eu — étude d’impact et solutions](Arret-2G-et-serveurs-Somfy)**

Vous y trouverez notamment :

- l’impact de l’arrêt de la 2G sur les SMS
- le remplacement des alertes par des notifications Home Assistant
- les notifications critiques iOS et Android
- l’impact d’un arrêt des serveurs Somfy

#### 🔋 Préserver les piles de la centrale

➡️ **[Optimisation de la durée de vie des piles de la centrale](Optimisation-duree-de-vie-des-piles)**

Trois approches y sont détaillées :

1. activation/désactivation de l’intégration ;
2. **intervalle de rafraîchissement dynamique** ;
3. fonctionnement sans rafraîchissement automatique avec synchronisations manuelles.

---

### 🏠 Fonctions de l’intégration

| Fonction | Documentation |
| --- | --- |
| 🚨 Armement / désarmement | [README principal](https://github.com/AuroreVgn/somfy-protexial#readme) |
| 📡 Capteurs et diagnostics | [Entités et fonctionnalités](Entites-et-fonctionnalites) |
| 🔄 Rafraîchissement dynamique | [Optimisation des piles](Optimisation-duree-de-vie-des-piles#avec-un-intervalle-de-rafraîchissement-variable) |
| ⏸️ Pause / réactivation des éléments | [Pause et maintenance des éléments](Pause-et-maintenance-des-elements) |
| 📜 Journal des événements | [Journal des événements](Journal-des-evenements) |
| ⚙️ Paramètres de la centrale | [Entités et fonctionnalités](Entites-et-fonctionnalites) |
| 🕐 Date et heure de la centrale | [Entités et fonctionnalités](Entites-et-fonctionnalites) |
| 🎨 Cartes et dashboards | [Dashboard](Dashboard) |

---

### 🚨 Sécurité et automatisations

#### Détecter une intrusion

Le Wiki contient des exemples d’automatisations permettant de croiser l’état global de l’alarme avec les détecteurs individuels.

➡️ **[Détection d’intrusions : comment faire ?](Detection-intrusions)**

#### Coupler Somfy avec d’autres équipements

Home Assistant permet d’utiliser l’état de la centrale Somfy avec des équipements provenant d’autres intégrations : caméras, éclairages, volets, notifications, etc.

➡️ **[Couplage Somfy Protexiom / Protexial avec d’autres systèmes](Couplage-avec-autres-systemes)**

---

### 🆘 Besoin d’aide ?

Avant d’ouvrir un ticket :

1. consultez la **[FAQ & dépannage](FAQ-et-depannage)** ;
2. activez si nécessaire le **[mode débug](Mode-debug)** ;
3. vérifiez si le problème est déjà présent dans les [Issues GitHub](https://github.com/AuroreVgn/somfy-protexial/issues).

Pour discuter de l’intégration et partager votre expérience :

💬 [Forum HACF — Intégration Custom : Centrale Somfy Protexial](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589)

---

### 🤝 Participer

Les tests sur d’autres générations de centrales, les retours d’expérience, les corrections de documentation et les contributions au code sont les bienvenus.

🐛 [Signaler un problème](https://github.com/AuroreVgn/somfy-protexial/issues) · 📦 [Dépôt GitHub](https://github.com/AuroreVgn/somfy-protexial)

---

### ☕ Soutenir le projet

Si cette intégration vous permet de continuer à utiliser votre centrale Somfy et que vous souhaitez soutenir son développement et sa maintenance :

<p>
  <a href="https://ko-fi.com/aurorevgn">
    <img src="https://storage.ko-fi.com/cdn/kofi4.png?v=3"
         alt="Soutenir le projet sur Ko-fi"
         height="45">
  </a>
</p>
