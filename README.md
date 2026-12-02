# 🃏 Chauffage Intelligent Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge&logo=homeassistantcommunitystore)](https://github.com/hacs/integration)
[![Version](https://img.shields.io/github/v/release/Blondel76/chauffage-intelligent-card?style=for-the-badge)](https://github.com/Blondel76/chauffage-intelligent-card/releases)

Cartes Lovelace pour l'intégration **[Chauffage Intelligent](https://github.com/Blondel76/chauffage-intelligent)** de Home Assistant.

Elles lisent directement les entités créées par l'intégration : **aucune entité à choisir à la main**, il suffit d'indiquer la pièce.

![Carte d'une pièce](https://raw.githubusercontent.com/Blondel76/chauffage-intelligent/main/images/screenshot-dashboard-piece.png)

> ⚠️ Cette carte **nécessite l'intégration Chauffage Intelligent**. Sans elle, les cartes restent vides.

---

## 📦 Installation

### Avec HACS (recommandé)

1. Ouvrez **HACS** dans Home Assistant.
2. Menu **⋮** (en haut à droite) → **Dépôts personnalisés**.
3. Ajoutez l'URL `https://github.com/Blondel76/chauffage-intelligent-card` avec la catégorie **Dashboard**.
4. Recherchez **Chauffage intelligent card** et cliquez sur **Télécharger**.
5. Rechargez la page du navigateur (**Ctrl + F5**).

### Manuelle

1. Copiez `chauffage-intelligent-card.js` dans `config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** :
   - URL : `/local/chauffage-intelligent-card.js`
   - Type : **Module JavaScript**
3. Rechargez la page du navigateur (**Ctrl + F5**).

---

## 🧩 Les 3 cartes

| Carte | Type | Réglages |
|---|---|---|
| **Pièce** | `custom:chauffage-intelligent-card` | `area` : la pièce |
| **Central** | `custom:chauffage-intelligent-central-card` | aucun |
| **Pièce sans thermostat** | `custom:chauffage-intelligent-sensor-card` | `name`, `area`, `temperature_entity`, `humidity_entity`, `window_entity` (tous optionnels) |

Les trois cartes ont un **éditeur visuel** : ajoutez-les depuis **Modifier le tableau de bord → Ajouter une carte**, puis cherchez « Chauffage intelligent ».

### Carte Pièce

```yaml
type: custom:chauffage-intelligent-card
area: bureau_salle_de_jeux
```

`area` est l'identifiant de la pièce Home Assistant, celui qu'on retrouve dans les entités de l'intégration (`sensor.securite_bureau_salle_de_jeux`). Dans l'éditeur visuel, il suffit de choisir la pièce dans la liste.

Elle affiche :

- un **cadran** avec la température, la consigne et le temps de chauffe du jour. L'anneau prend la couleur de l'état de sécurité (gris, vert, orange, rouge) ;
- un **badge** Chauffe / Au repos / Éteint ;
- la **raison de l'alerte** quand la pièce est en orange ou en rouge, avec un bouton **Réarmer** après un défaut « la température ne monte pas » ;
- des **puces** colorées : humidité, aération, fenêtre/porte, et Boost (un appui l'active ou l'arrête).

### Carte Central

```yaml
type: custom:chauffage-intelligent-central-card
```

Marche/arrêt général, mode de la maison, temps de chauffe de la chaudière (gaz), nombre de pièces en chauffe, trop froides et trop chaudes, et températures extérieures du jour si elles sont configurées.

### Carte Pièce sans thermostat

Pour une pièce non chauffée ou un appareil (cave, congélateur…).

```yaml
type: custom:chauffage-intelligent-sensor-card
name: Cave
temperature_entity: sensor.cave_temperature
humidity_entity: sensor.cave_humidity   # optionnel
window_entity: binary_sensor.cave_porte # optionnel
area: cave                              # optionnel
```

Seules les informations dont l'entité est renseignée sont affichées.

---

## 🎨 Thème

Les cartes gardent **toujours un thème sombre**, même si le profil Home Assistant est en thème clair.

---

## 🔎 Vérifier la version chargée

Après une mise à jour, la version de la carte est indiquée :

- dans l'**éditeur visuel** de la carte Pièce ;
- dans la **console du navigateur** (touche **F12**, onglet **Console**) : `CHAUFFAGE-INTELLIGENT-CARD v2.9.0`.

Si l'ancienne version apparaît encore, videz le cache du navigateur (**Ctrl + F5**). Dans l'application mobile : **Paramètres → Application compagnon → Débogage → Réinitialiser le cache du frontend**.
