# Rapport de Développement — World Data Pulse

## Projet de Visualisation Interactive D3.js · 2026

\---

## 1\. Introduction et Contexte

**World Data Pulse** est une application de visualisation de données mondiales développée avec la bibliothèque D3.js (v7). Elle transforme des données complexes sur le climat, l'économie et la géographie mondiale en interfaces interactives claires et engageantes.

L'application se compose de **quatre pages HTML interconnectées** :

* `index.html` — Page d'accueil et navigation centrale
* `globe.html` — Globe 3D interactif (projection orthographique)
* `climat.html` — Dashboard climatique (carte choroplèthe + courbe CO₂)
* `economie.html` — Dashboard économique (bar chart racing + scatter plot)

\---

## 2\. Choix des Données

### Sources utilisées

* **Our World in Data** — Données CO₂ par habitant et IDH (ourworldindata.org)
* **NOAA (NASA GISS)** — Anomalies de température historiques (data.giss.nasa.gov)
* **Banque mondiale** — PIB par habitant 2000–2022 (worldbank.org)
* **Natural Earth / TopoJSON** — Géométries pays (cdn.jsdelivr.net/npm/world-atlas)
* // Déjà présent dans votre code - pas besoin de fichier local !
* const TOPO\_URL = 'https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json';
* Alternative si vous voulez absolument un fichier local :
* 
* Exécutez cette commande dans votre terminal :
* 
* bash
* \# Avec curl (Linux/Mac)
* curl -o data/geographie/countries-110m.json https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json

### Critère de sélection

Les données couvrent **30 pays** représentant toutes les régions du monde, y compris des pays du Maghreb (Tunisie, Algérie, Maroc) pour ancrer la visualisation dans un contexte régional. Les séries temporelles s'étendent de 1990 à 2022 pour montrer des tendances significatives.

### Format

Données **embarquées en JSON** dans chaque page HTML pour garantir le fonctionnement sans serveur, avec fallback gracieux si le CDN de topojson est inaccessible.

\---

## 3\. Processus de Développement

### Phase 1 — Architecture et maquettage (2 jours)

Définition de l'architecture multi-pages avec navigation commune. Choix de la palette de couleurs (blanc, teal, amber, coral) pour un confort visuel optimal sur fond blanc.

### Phase 2 — Globe interactif (3 jours)

La page `globe.html` constitue le cœur technique du projet :

* Projection `d3.geoOrthographic` pour la vue sphérique 3D
* Drag interactif via `d3.drag()` pour la rotation par glisser-déposer
* Zoom via `d3.zoom()` avec plage \[0.5×, 5×]
* Choroplèthe dynamique changeant selon l'indicateur sélectionné
* Rotation automatique avec `d3.timer()`

**Défi majeur** : La correspondance entre les codes numériques TopoJSON (ISO 3166-1 numérique) et les codes ISO alpha-3 a nécessité la construction manuelle d'une table de correspondance (`NUM\_TO\_ISO`).

### Phase 3 — Dashboard Climat (2 jours)

* Carte choroplèthe plate (`d3.geoNaturalEarth1`) avec slider temporel
* Échelle de couleur en 6 stops (bleu → vert → jaune → orange → rouge)
* Courbe CO₂ animée avec `stroke-dasharray` pour l'effet de dessin progressif
* Zone remplie sous la courbe (`d3.area()`) pour renforcer la lisibilité

### Phase 4 — Dashboard Économie (2 jours)

* **Bar chart racing** : animation par `d3.interval()` avec interpolation linéaire entre années pivots, transition fluide des barres via `.textTween()`
* **Scatter plot** : échelle logarithmique X (`d3.scaleLog`) pour mieux distribuer les pays, bulles à taille proportionnelle à la population, ligne de tendance log-linéaire

### Phase 5 — Finitions et intégration (1 jour)

Navigation unifiée, infobulles sur chaque visualisation, transitions CSS cohérentes.

\---

## 4\. Décisions de Conception

### Palette chromatique

|Couleur|Usage|Valeur hex|
|-|-|-|
|Teal|Thème principal, climat|`#0f9b8e`|
|Amber|Économie, alertes|`#d97706`|
|Coral/Rouge|Émissions CO₂, danger|`#e05c3a`|
|Bleu|Population, information|`#2563eb`|
|Gris clair|Fond, bordures (neutre)|`#f7f8fa`|

**Fond blanc** sur toutes les pages pour maximiser le contraste et la lisibilité. Les couleurs d'accent sont utilisées avec parcimonie pour créer une hiérarchie visuelle claire.

### Typographie

Police **DM Sans** (Google Fonts) pour le corps de texte : lisibilité optimale, moderne sans être générique. **DM Serif Display** pour les titres : contraste entre les deux polices qui donne caractère et professionnalisme.

### Interactivité

Chaque visualisation propose au minimum :

1. **Survol** — infobulle détaillée sur chaque élément
2. **Clic** — action contextuelle (centrer le globe, sélectionner un pays)
3. **Contrôle temporel** — slider d'année pour naviguer dans l'histoire des données

### Navigation inter-dashboards

Barre de navigation persistante en `position: sticky` permettant de passer d'un dashboard à l'autre sans perdre le contexte. La page active est visuellement mise en valeur par sa couleur thématique.

\---

## 5\. Fonctionnalités Interactives Détaillées

### Globe (globe.html)

|Interaction|Comportement|
|-|-|
|Glisser-déposer|Rotation du globe sur les axes X et Y|
|Molette|Zoom avant/arrière (×0.5 à ×5)|
|Survol pays|Infobulle avec valeur de l'indicateur|
|Clic pays|Fiche détaillée + recentrage animé|
|Bouton indicateur|Re-colorisation du globe (transition 400ms)|
|Bouton rotation|Timer D3 (0.15°/frame)|

### Climat (climat.html)

|Interaction|Comportement|
|-|-|
|Slider d'année|Recolorisation choroplèthe + mise à jour stats|
|Survol carte|Infobulle anomalie de température|
|Courbe CO₂|Animation de dessin au chargement|

### Économie (economie.html)

|Interaction|Comportement|
|-|-|
|Bouton Play|Défilement automatique 2000–2022 (1s/an)|
|Bouton Pause|Arrêt de l'animation|
|Slider|Saut direct à une année|
|Survol bubble|Infobulle PIB + IDH + population|

\---

## 6\. Défis Rencontrés et Solutions

### Défi 1 : Correspondance des codes pays

**Problème** : TopoJSON utilise des codes numériques (ex: 840 pour les USA), incompatibles avec les codes ISO alpha-3 de nos données.
**Solution** : Construction d'une table de correspondance manuelle `NUM\_TO\_ISO` couvrant les 30 pays les plus importants.

### Défi 2 : Performance du bar chart racing

**Problème** : Les transitions simultanées de 10 barres, 10 labels et 10 valeurs numériques causaient des saccades.
**Solution** : Utilisation du pattern D3 `join(enter, update, exit)` avec `.textTween()` pour interpoler les nombres pendant la transition, ce qui maintient la fluidité.

### Défi 3 : Échelle logarithmique pour le scatter plot

**Problème** : Sur une échelle linéaire, 80% des pays se retrouvent compressés dans le coin inférieur gauche.
**Solution** : `d3.scaleLog()` sur l'axe PIB, qui distribue visuellement les pays de manière bien plus révélatrice de la corrélation PIB-IDH.

### Défi 4 : Rotation globe et zoom simultanés

**Problème** : D3 `drag` et `zoom` interfèrent mutuellement sur le même SVG.
**Solution** : Application du zoom sur le SVG entier et du drag sur la projection (paramètre `.rotate()`), avec mise en pause du timer de rotation automatique pendant le drag.

### Défi 5 : Accessibilité des couleurs

**Problème** : Les gradients de couleur doivent être lisibles pour les personnes daltoniennes.
**Solution** : Utilisation de gradients allant du clair vers le foncé dans une même teinte (pas uniquement rouge/vert), et ajout d'infobulles textuelles sur chaque élément coloré.

\---

## 7\. Technologies et Librairies

|Technologie|Version|Usage|
|-|-|-|
|D3.js|v7|Visualisations, projections, transitions|
|TopoJSON|v3|Décodage des géométries de carte|
|Natural Earth|110m|Données cartographiques mondiales|
|Google Fonts (DM Sans/Serif)|—|Typographie|
|HTML5 / CSS3|—|Structure et mise en page|
|JavaScript (ES2022)|—|Logique applicative|

**Aucun framework** (React, Vue...) utilisé — code D3 pur pour démontrer la maîtrise de la librairie.

\---

## 8\. Résultats et Perspectives

### Ce qui a été accompli

* Visualisation de données de **30 pays** sur **4 indicateurs** et **33 ans** d'histoire
* **3 types de visualisations** distincts : globe 3D, choroplèthe, bar chart racing, scatter plot
* Navigation fluide entre dashboards avec identité visuelle cohérente
* Code entièrement **commenté et structuré** pour la maintenance

### Améliorations possibles

1. Chargement de données réelles via l'API Our World in Data
2. Export des visualisations en PNG/SVG
3. Mode sombre
4. Ajout d'un cinquième dashboard "Population" avec pyramides des âges
5. Comparateur de pays (sélectionner deux pays et afficher côte à côte)

\---

## 9\. Conclusion

World Data Pulse démontre comment D3.js peut transformer des données brutes en récits visuels compréhensibles et engageants. La combinaison d'un globe 3D interactif, de cartes choroplèthes animées et d'un bar chart racing offre plusieurs "couches" d'exploration des mêmes données, permettant à chaque utilisateur de trouver la visualisation qui correspond à sa question.

Le projet respecte les principes fondamentaux de la visualisation de données :

* **Clarté** : chaque graphique a un message unique
* **Honnêteté** : pas de distorsion des échelles ou des axes
* **Interactivité** : l'utilisateur explore à son rythme
* **Esthétique** : palette harmonieuse, typographie soignée, animations fluides

\---

*Rapport rédigé dans le cadre du module Visualisation Interactive — 2026*

