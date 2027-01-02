# Densité résidentielle et accessibilité aux transports publics à Marly (FR)

## 1. Contexte et objectifs

Dans un contexte de densification urbaine et de transition vers des modes de déplacement plus durables, l’articulation entre développement résidentiel et desserte en transports publics constitue un enjeu d’aménagement du territoire. À Marly, dans l’agglomération fribourgeoise, le développement de quartiers tels que l’Ancienne Papeterie invite à examiner cette relation.

**Dans quelle mesure la densité résidentielle est-elle associée à l’accessibilité aux transports publics dans la commune de Marly ?**

H1 : la densité résidentielle est plus élevée à proximité des arrêts de bus.

H2 : la densité résidentielle est plus élevée lorsque l’arrêt de bus le plus proche est desservi par davantage de lignes distinctes.

L’étude associe la cartographie des densités et de deux indicateurs d’accessibilité à une modélisation statistique, puis à une analyse spatiale des prédictions et des résidus.

## 2. Méthodologie

### Géodonnées et incertitudes de mesure

La [STATPOP 2025](https://statistik.admin.ch/fr/asset/36856441) de l’Office fédéral de la statistique (OFS) renseigne les effectifs de population par cellule de 100 × 100 m. La distance entre un domicile et le centroïde de sa cellule peut atteindre 70,71 m, soit la moitié de la diagonale.

Les limites communales proviennent de [swissBOUNDARIES3D 2026](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d) (swisstopo), dont la précision planimétrique annoncée est de ± 0,5 m. Les [données GTFS 2026](https://data.opentransportdata.swiss/en/dataset/timetable-2026-gtfs2020) d’Open Data Mobilité Suisse décrivent l’offre théorique de bus, avec un décalage d’un millésime par rapport à la population. La documentation consultée ne précise pas l’exactitude métrique des coordonnées des arrêts.

### Prétraitements et modélisation

Le modèle QGIS automatise les traitements en CH1903+ / LV95 (EPSG:2056). Il sélectionne les cellules intersectant Marly et conserve les 275 cellules habitées (BBTOT \> 0). Une zone tampon de 2 000 m intègre les arrêts voisins pour limiter les effets de bord.

Les jointures entre stops, stop_times, trips et routes permettent de sélectionner les bus (route_type = 3 ou 700 à 799) et de compter les route_id distincts par arrêt. Le modèle calcule la distance à vol d’oiseau du centroïde à l’arrêt le plus proche, puis rattache les deux indicateurs aux cellules par l’identifiant RELI (voir annexe).

Sous Python, la densité résidentielle (BBTOT, hab./ha) est la variable à expliquer. Les variables explicatives sont la distance à l’arrêt le plus proche (HubDist, m) et le nombre de lignes qui le desservent (nb_lignes). Une répartition aléatoire (graine 42) réserve 220 cellules à l’entraînement (80 %) et 55 au test (20 %).

## 3. Résultats et discussion

### Distribution spatiale de la densité et de l’accessibilité

La densité résidentielle moyenne atteint 34,88 hab./ha, pour une médiane de 24 hab./ha et des valeurs comprises entre 3 et 224 hab./ha. Les densités les plus élevées se concentrent principalement dans les secteurs centraux et au nord du tissu urbanisé. À l’ouest et au sud-ouest, les cellules habitées sont plus dispersées et généralement moins peuplées (figure 1).

![Densité résidentielle observée](img/carte1.png)

*Figure 1 – Densité résidentielle observée.*

La distance moyenne à l’arrêt le plus proche s’élève à 429,45 m, avec des valeurs comprises entre 6,63 et 1 908,15 m. Les secteurs centraux sont généralement proches des arrêts, tandis que certaines cellules périphériques en sont éloignées de plus d’un kilomètre (figure 3).

![Distance au plus proche arrêt de bus](img/carte3.png)

*Figure 3 – Distance au plus proche arrêt de bus.*

Le nombre de lignes desservant l’arrêt le plus proche varie de 1 à 7, pour une moyenne de 4,11 lignes. L’offre la plus diversifiée se concentre dans le centre-est. Certains secteurs densément peuplés du nord sont en revanche associés à un arrêt desservi par une seule ligne (figure 4).

![Nombre de lignes au plus proche arrêt](img/carte4.png)

*Figure 4 – Nombre de lignes au plus proche arrêt.*

### Comparaison des modèles et interprétation

Tableau 1 – Performances des quatre modèles sur les 55 cellules de test

| **Modèle**                   | **R²**     | **RMSE (hab./ha)** | **MAE (hab./ha)** |
|------------------------------|------------|--------------------|-------------------|
| M0 – Moyenne d’entraînement  | −0,0425    | 45,19              | 29,81             |
| M1 – Distance                | 0,0125     | 43,98              | 29,26             |
| M2 – Nombre de lignes        | −0,0331    | 44,99              | 29,82             |
| **M3 – Régression multiple** | **0,0184** | **43,85**          | **29,33**         |

Le modèle M3 est retenu car il présente le R² le plus élevé et la racine de l’erreur quadratique moyenne (RMSE) la plus faible. Le modèle M1 présente toutefois une erreur absolue moyenne (MAE) légèrement inférieure. L’ajout du nombre de lignes ne réduit la RMSE que de 0,13 hab./ha. Le pouvoir prédictif de M3 reste faible.

À nombre de lignes constant, une augmentation de 100 m de la distance à l’arrêt est associée à une diminution moyenne de 2,54 hab./ha (p \< 0,001). Cette relation soutient H1. À distance constante, une ligne supplémentaire est associée à une hausse estimée de 0,75 hab./ha. Cette association n’est pas statistiquement significative (p = 0,412) : les résultats ne permettent pas de confirmer H2.

### Prédictions et analyse des résidus

La comparaison des densités observées et prédites (figures 1 et 2) révèle un lissage important des contrastes spatiaux. Le modèle reproduit difficilement les fortes concentrations résidentielles et génère quatre prédictions négatives, impossibles pour une densité de population. Ces valeurs ont été conservées pour rendre visible cette limite de la régression linéaire.

![Densité résidentielle prédite](img/carte2.png)

*Figure 2 – Densité résidentielle prédite.*

Les résidus (densité observée moins densité prédite) varient de −38,51 à 186,29 hab./ha. Sur les 275 cellules d’entraînement et de test réunies, le modèle surestime la densité de 170 cellules et sous-estime celle des 105 autres. Les sous-estimations les plus importantes se concentrent notamment au nord, tandis que plusieurs secteurs du sud-est présentent une surestimation (figure 5).

![Résidus de la régression](img/carte5.png)

*Figure 5 – Résidus de la régression.*

L’indice de Moran, calculé avec les huit plus proches voisins et 999 permutations, révèle une autocorrélation spatiale positive des résidus (I = 0,3153 ; p = 0,001). Les cellules voisines présentent donc souvent des erreurs similaires. La typologie du bâti, l’affectation du sol ou la topographie pourraient contribuer à expliquer ces regroupements.

### Incertitudes et limites

Les intervalles de prédiction à 95 % permettent de quantifier l’incertitude associée à chaque densité prédite plutôt qu’à la seule relation moyenne estimée. Leur largeur moyenne atteint 141,99 hab./ha, traduisant une forte incertitude. Sur l’ensemble de test, 50 observations sur 55 (90,91 %) se situent dans ces intervalles, en dessous du taux nominal de 95 %.

Pour évaluer l’incertitude de visualisation, deux discrétisations en cinq classes ont été comparées : les intervalles égaux et les quantiles. Parmi les 275 cellules, 210 changent de classe (76,36 %). Ce test illustre la sensibilité de la représentation aux seuils choisis, indépendamment des classes retenues pour les cartes finales.

La distance à vol d’oiseau ne tient compte ni du réseau piéton ni du relief, tandis que le nombre de lignes ne renseigne pas sur leur fréquence. L’autocorrélation spatiale des résidus invite également à interpréter avec prudence les tests statistiques et les intervalles estimés.

En somme, les cellules proches des arrêts sont en moyenne plus densément peuplées, mais les deux indicateurs d’accessibilité ne suffisent pas à expliquer les contrastes résidentiels observés à Marly. Cette association ne permet pas de conclure à un lien causal.

## 4. Données et métadonnées

Pour faciliter la recherche, l’accès, l’interopérabilité et la réutilisation des données (principes FAIR), le GeoPackage distingue les couches sources, intermédiaires, d’entrée et de résultats. Les métadonnées des principales couches précisent leur provenance, leur contenu et leurs conditions d’utilisation. Le modèle QGIS, le notebook Python, le fichier d’environnement et le README documentent les étapes de reproduction.

Téléchargement du projet complet : \[https://unils-my.sharepoint.com/:u:/r/personal/nina_devito_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnina%5Fdevito%5Funil%5Fch%2FDocuments%2FDeVito%5FNina%5Fprojet%2Ezip&parent=%2Fpersonal%2Fnina%5Fdevito%5Funil%5Fch%2FDocuments&share=cQqiMyLTYzr8Tb7NQ%2DyI%2DjLAEgUDFTC4%5Fc8lucfT%2DHuH8Ep%2DDw]

## 5. Déclaration d'utilisation d'IA

Dans le cadre de ce projet individuel, l'intelligence artificielle (ChatGPT, OpenAI) a été utilisée comme un outil d'accompagnement méthodologique, technique et rédactionnel. Son utilisation a notamment porté sur la génération et la correction de codes Python, la résolution de difficultés techniques dans QGIS, la relecture et correction du rapport ainsi que sa mise en forme via Markdown et sa publication.

| Activité | None | Minimal | Targeted | Collaborative | Majority |
|---|:---:|:---:|:---:|:---:|:---:|
| Brainstorming | | | | X | |
| Research/Comprehension | | | X | | |
| Programming/Analysis | | | | | X |
| Writing/Editing | | | X | | |
| Proofreading | | | | X | |
| Formatting | | | | X | |
| Design | | | X | | |
| Translation | X | | | | |

## Annexe

![Schéma des prétraitements géographiques](img/schema.png)
