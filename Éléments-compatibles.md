L'intégration Somfy Protexial & Protexiom permet de récupérer les informations des différents équipements associés à une centrale d'alarme.

## 📋 Liste des équipements supportés

### 🛡️ Centrale et transmetteur

| Équipement | Libellé Somfy |
|---|---|
| Centrale d'alarme / transmetteur téléphonique | `Tr Tél` |

### 🚪 Détecteurs d'ouverture

| Équipement | Libellé Somfy |
|---|---|
| Détecteur d'ouverture de porte | `DO` |
| Détecteur d'ouverture de fenêtre | `DO` |
| Détecteur d'ouverture et de bris de vitre | `DO vitre` |
| Détecteur d'ouverture de porte de garage | `DO gar` |

### 🚶 Détecteurs de mouvement

| Équipement | Libellé Somfy |
|---|---|
| Détecteur de mouvement classique | `DM` |
| Détecteur de mouvement pour (petits) animaux domestiques | `DM` |
| Détecteur de mouvement avec prise d'images | `DM image` |

> [!NOTE]
> Les détecteurs de mouvement classiques et ceux compatibles avec les animaux domestiques sont identifiés de manière identique par la centrale.

> [!IMPORTANT]
> La récupération des photos prise par les détecteurs avec prise d'image n'est pas supportée à moins de se lancer dans [ce complexe projet](https://github.com/AuroreVgn/somfy-protexial/wiki/Arret-2G-et-serveurs-Somfy#%EF%B8%8F-r%C3%A9cup%C3%A9ration-des-images-sans-alarmsomfyeu).

### 🔥 Détecteurs de fumée

| Équipement | Libellé Somfy |
|---|---|
| Détecteur de fumée | `D. fumée` |

### 🔊 Sirènes

| Équipement | Libellé Somfy |
|---|---|
| Sirène intérieure | `Sir int` |
| Sirène extérieure | `Sir ext` |

### 🔢 Claviers

| Équipement | Libellé Somfy |
|---|---|
| Clavier de commande | `Clavier` |
| Clavier LCD | `Cl lcd` |

### 🎮 Télécommandes

| Équipement | Libellé Somfy |
|---|---|
| Télécommande 2 touches (marche/arrêt) | `TC 2` |
| Télécommande 4 touches (marche/arrêt + zones) | `TC 4` |
| Télécommande multi-applications | `TC multi` |

### 🔑 Badges

| Équipement | Libellé Somfy |
|---|---|
| Badge RFID | `Badge` |

---

## 📊 Informations disponibles par équipement

Les informations récupérées dépendent du type d'équipement et des données mises à disposition par la centrale.

| Équipement | Piles | Liaison radio | Alarme | Autoprotection | Ouverture | Mise en Pause* |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Centrale / transmetteur | ✅ | ✅ | ✅ | ✅ | — | — * |
| Détecteur d'ouverture | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Détecteur d'ouverture et de bris de vitre | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Détecteur d'ouverture de garage | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Détecteur de mouvement | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Détecteur de mouvement pour animaux | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Détecteur de mouvement avec images | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Détecteur de fumée | ✅ | ✅ | ✅ | — | — | ✅ |
| Sirène intérieure | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Sirène extérieure | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Clavier | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Clavier LCD | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Télécommande 2 touches | — | — | ✅ | — | — | ✅ |
| Télécommande 4 touches | — | — | ✅ | — | — | ✅ |
| Télécommande multisystème | — | — | ✅ | — | — | ✅ |
| Badge RFID | — | — | ✅ | — | — | ✅ |

### Légende

- ✅ Information prise en charge par l'intégration, sous réserve de sa disponibilité sur la centrale.
- — Information non applicable ou non prise en charge pour cet équipement.

* La centrale dispose de commandes spécifiques d'ouverture et de fermeture de la mémoire. Cette dernière et la mise en pause nécessitant la configuration des identifiants installateur.

---

## 🌍 Compatibilité multilingue

L'identification des équipements prend en charge les libellés des interfaces Somfy dans les langues suivantes :

- 🇫🇷 Français
- 🇬🇧 Anglais
- 🇩🇪 Allemand
- 🇪🇸 Espagnol
- 🇮🇹 Italien
- 🇳🇱 Néerlandais

L'identification repose sur le type d'équipement communiqué par la centrale et non sur le nom personnalisé attribué par l'utilisateur.

---

## ❓ Équipements non-testés

Les équipements suivants ne disposent pas encore d'une identification spécifique confirmée :

- Détecteur de mouvement extérieur
- Détecteur de mouvement pour gros chien
- Détecteur audiosonique de bris de vitre
- Détecteur d'ouverture de volet roulant
- Détecteur de présence d'eau
- Détecteur de coupure secteur

Certains de ces équipements peuvent néanmoins être reconnus sous un libellé générique, notamment `DM` ou `DO`, sans nécessiter de modification de l'intégration.

> [!NOTE]
> L'absence d'un équipement dans la liste des équipements supportés ne signifie pas nécessairement qu'il est incompatible avec l'intégration.

---

## 🐛 Signaler un équipement non reconnu

Si un équipement est absent de cette liste ou incorrectement identifié, n'hésitez pas à ouvrir une issue sur [GitHub](https://github.com/AuroreVgn/somfy-protexial/issues/new).


> [!CAUTION]
> Ne communiquez jamais vos identifiants, mots de passe, codes d'accès ou cartes d'authentification.
> Pensez également à masquer vos informations personnelles dans les captures d'écran et les journaux.

---

⬅️ [Retour à l’accueil](Home)