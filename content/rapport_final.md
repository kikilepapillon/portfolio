<div style="text-align: justify">

# Rapport final

## 1. Cartes et visualisations

## 2. Contexte et objectifs
### 2.1 Question de recherche
**Ma question de recherche est:** Dans le canton de Neuchâtel, pendant un été sec, les prairies et pâturages restent-t-ils plus verts près des tourbières en compariason avec un été normal?

Dans le contexte actuel de réchauffement climatique, depuis les 30 dernières années aucun été n'a été "normal". 
J'ai choisit l'été **2020** comme été "normal", car il affiche **+0.9 °C** par rapport norme 1981-2010 avec de fortes précipitations en fin aout [1]. L'été **2026**, lui, est le plus chaud jamais enregistré en Suisse depuis 1864, avec **+3,4 °C** par rapport à la norme 1991-2020, et il a été accompagné d'une sécheresse extrême [2].

### 2.2 Contexte
Les tourbières représentent un écosystème d’importance nationale, car elles sont des stock de carbone important, des réservoirs d'eau et contribue à la diversité écologique et le paysage Suisse. Cette étude vise à savoir si ces milieux humides maintiennent les prairies et pâturages plus verts à proximité lors d'un été sec. La réponse permettrait de mieux comprendre les effets du changement climatique sur ces écosystèmes. 

### 2.3 Plan d'étude
Pour mener à bien ce projet, le NDVI moyen de juin à aout pour 2020 et 2026, l'altitude et la distances au marais seront calculés sur les prairies et pâturges. Ensuite, un modèle de régression linéaire sera ajusté sur les variables distance tourbières et altitude pour prédire le NDVI. Additionnelement, le NDVI moyen 2020 et 2026 sera calculé sur les tourbières. 

### 2.4 Hypothèses 
- **H1** : L'altitude est déterminante : plus on monte, moins l'effet de la tourbière est marqué.
- **H2** : Pendant un été sec, près des tourbières le NDVI juin-août moyen des prairies et pâturages est plus élevé.

## 3. Méthodologie
### 3. 1 Origine des données
| Nom | Fournisseur | Type | URL | Date de téléchargement | Système de coordonnées | Résolution | Rôle | Incertitude |
|---|---|---|---|---|---|---|---|---|
| Sentinel-2 L2A, juin-août 2020 et 2026 | Copernicus | Raster | https://dataspace.copernicus.eu | [07.12.2026 et 29.12.2026] | UTM 31N/32N (EPSG:32631/32632) | 10 m (SCL 20 m) | Variable à expliquer (NDVI) | Localisation : environ ±12,5 m [3], Réflectance : environ ±5 % [4]|
| Inventaire des hauts-marais  | OFEV | Vecteur (polygones) | https://data.geo.admin.ch/browser/index.html#/collections/ch.bafu.bundesinventare-hochmoore | [07.12.2026] | EPSG:2056 | échelle 1:25 000 [7]| Variable explicative | pas communiqué |
| swissALTI3D | swisstopo | Raster | https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d | [07.12.2026] | EPSG:2056 | 10 m | Variable explicative (altitude) | ±0,5 m [5] |
| Statistique de la superficie (Arealstatistik) | OFS | Vecteur (points, maille de 100 m) | https://statistik.admin.ch/fr/asset/36824941 | [07.12.2026] | EPSG:2056 | 100 m | Masque prairies et pâturages | Position exacte (grille fixe de 100 m) [6] |
| swissBOUNDARIES3D (limite cantonale) | swisstopo | Vecteur (polygones) | https://www.swisstopo.admin.ch/de/landschaftsmodell-swissboundaries3d | [07.12.2026] | EPSG:2056 | sans objet | Zone d'étude, habillage des cartes |  Précision élevée (basée sur la mensuration officielle) [8] |

*Tableau 1. Récapitulatif de l'origine des données.*

**Explaction choix haut marais:** Un haut-marais est synonyme de tourbière. Les hauts-marais sont des tourbières car leur sous-sol est constitué d'une épaisse couche de tourbe, alimentée essentiellement par les précipitations [9].

### 3.2 Chaîne de pré-traitement

#### **Schéma récapitulatif**

![](figures/schema.png)

*figure 1. Schéma récapitulatif de la chaîne de pré-traitement*

#### **Données vectorielles** 
(Voir le [point 5.2 du code_maître](https://kikilepapillon.github.io/portfolio/content/mon-projet/#id-5-2-donn-es-vectorielles) pour l'explication détaillée.)

- **Seléction attributaire** du canton de Neuchâtel sur swissBOUNDARIES3D pour créer la zone d'étude.
- **Clip** de l'Inventaire des hauts-marais sur la zone d'étude.
- **Seléction multiple** des prairies et pâturages sur Arealstatistik, puis **Clip** sur la zone d'étude.
- **Calcul de distance au plus proche** des points de prairies et pâturages au hauts-marais et créer un tableau d'analyse.

#### **Données rasters** 
(Voir le [point 2. du code_maître](https://kikilepapillon.github.io/portfolio/content/mon-projet/#id-2-obtention-des-donn-es-source-raster) pour le détail de l'obtention des fichiers sources raster et voir point [point 5.3 du code_maître](https://kikilepapillon.github.io/portfolio/content/mon-projet/#id-5-3-donn-es-raster) pour le détail de la chaîne de pré-traitement)


- **Calcul du NDVI par images** à partir des bandes B04 et B08 de juin à août d'une année: (B08 − B04) / (B08 + B04) et mettre les pixels indésiré en `NaN` avec la bande SCL. (On garde que les valeurs de NDVI représentant du la végétation)
- **Calcul de la moyenne** sur tous les NDVI par images. On trouve un NDVI moyen estival pour une années (avec la valeur moyenne a chaque pixel)
-  **Mask** du NDVI moyen par année sur la zone d'étude. 
- **Extraction aux points** de prairies et pâturages les valeurs de NDVI moyen et altitude (swissALTI3D) et ajout des ces valeurs au tableau d'analyse.

### 3.3 Choix du modèle de régression

 Pour choisir la forme du modèle, j'ai comparé pour chaque années des polynômes de degré 1 à 5 sur les deux variables: la distance aux hauts-marais en km (`dist_km`) et l'altitude en centaines de mètres (`alt_100m`). Les données ont été séparées au hasard en un échantillon d'entraînement (80 %) et un échantillon test (20 %). Chaque polynôme est ajusté sur l'échantillon d'entraînement, puis évalué par son R² sur les deux échantillons test. Une visualisation graphique a été ajouté pour vérifier le surapprentissage. Le modèle de régression à ensuite été construit avec les degrés qui donnait le meilleur R² pour chaques variables et une interaction entre les variables `dist_km` et `alt_100m` va être ajoutée au modèle et testée pour pouvoir vérifier H2.

## 4. Résultas
### 4.1 Résultats NDVI

![](figures/NDVI_moyen.png) 

*figure 2. Graphique du NDVI moyen juin-août 2020 et 2026 des prairies et pâturages*

![](figures/NDVI_selon_dist_alti.png)

*figure 3. Graphique du NDVI moyen juin-août 2020 et 2026 selon la distance aux tourbières et l'altitude*

### 4.2 Résultats modèle
#### Choix du modèle

![](figures/resultats_choix_modele1.png)

*figure 4. Graphique de regression polynomiale de degrés 1 à 5 sur la distance aux tourbières et l'altitude sur les prairies et pâturages*

|   année | variable   |   Degré 1 |   Degré 2 |   Degré 3 |   Degré 4 |   Degré 5 |
|--------:|:-----------|----------:|----------:|----------:|----------:|----------:|
|    2020 | alt_100m   |     0.09  |     0.095 |     0.098 |     0.098 |     0.098 |
|    2020 | dist_km    |     0.065 |     0.065 |     0.068 |     0.069 |     0.076 |
|    2026 | alt_100m   |     0.059 |     0.079 |     0.086 |     0.091 |     0.091 |
|    2026 | dist_km    |     0.083 |     0.083 |     0.082 |     0.091 |     0.105 |

*Tableau 2.  R² sur l'échantillon test selon le degré du polynôme*


|   année | variable   |   Degré 1 |   Degré 2 |   Degré 3 |   Degré 4 |   Degré 5 |
|--------:|:-----------|----------:|----------:|----------:|----------:|----------:|
|    2020 | alt_100m   |     0.079 |     0.084 |     0.089 |     0.089 |     0.09  |
|    2020 | dist_km    |     0.062 |     0.062 |     0.064 |     0.07  |     0.073 |
|    2026 | alt_100m   |     0.041 |     0.064 |     0.072 |     0.077 |     0.077 |
|    2026 | dist_km    |     0.076 |     0.076 |     0.076 |     0.087 |     0.1   |

*Tableau 3.  R² sur l'échantillon d'entrainement selon le degré du polynôme*

On s'apercoit que pour toutes les variables le R² d'entrainement ne prend aucun gain significatif sur tous les degrés. Sauf, pour la variable `alti_100m` de 2026 qui a une nette amélioration sur les trois premier dégrés sur l'entrainement (0.041 à 0.064 à 0.072), et également sur le test (0.059 à 0.079 à 0.086). Selon, moi l'amélioration du R² au troisième degré est dû au sur apprentissage, car visuellement sur le la *figure 4.* le nuage de points prend la forme d'une parabole concave. 

**Résumé choix du modèle:** Pour 2020 le modèle sera uniquement linéaire. Pour 2026 le modèle sera linéaire sur la variable `dist_km` et un polynome de degrés 2 sera utilisé sur la variable `alt_100m`.

#### Performance du modèle

| | Coefficient 2020 | p-valeur 2020 | Coefficient 2026 | p-valeur 2026 |
|:--|--:|--:|--:|--:|
| Constante | 0.6648 | < 0.001 | 0.3976 | < 0.001 |
| dist_km | -0.0046 | 0.003 | -0.0202 | < 0.001 |
| alt_100m | 0.0098 | < 0.001 | 0.0480 | < 0.001 |
| alt_100m² | – | – | -0.0026 | < 0.001 |
| dist_km × alt_100m | 0.0000 | 0.852 | 0.0011 | < 0.001 |
| **R² (test)** | **0.104** | | **0.108** | |
| **RMSE (test)** | **0.070** | | **0.106** | |
| **MAE (test)** | **0.052** | | **0.086** | |

*Tableau 4.  Modèles OLS 2020 et 2026 avec interaction distance × altitude avec coefficients et performances sur l'échantillon test*

Ce modèle quantifie une intéraction `dist_km × alt_100m` pour 2026 mais pas pour 2020. Ce qui signifie que le NDVI est modéliser de la manière suivante:

**ndvi_2020 = 0.6648 − 0.0046 x distance_km + 0.0098 x altitude_100m**

**ndvi_2026 = 0.3976 + (-0.0202 + 0.0011 x altitude_100m ) x distance_km + 0.0480 x altitude_100m − 0.0026 x altitude_100m²**

### 4.3 Résidus

![](figures/residus_2020.png)

![](figures/residus_2026.png)

*figure 5. Résidus sur l'échantillon test (20%) pour 2020 et 2026*

### 4.4 Prédictions et incertitude

Nous avons retenu l'intervalle de prédiction à 95 % : pour un point prédit donné, il indique l'intervalle dans lequel le NDVI observé a 95 % de chances de se trouver.

![](figures/NDVI_predit.png)

*figure 6. Prédiction du NDVI selon nos modèles pour 2020 et 2026.*

L'intervalle de prédiction pour **2020: ± 0.132 NDVI**.

L'intervalle de prédiction pour **2026 ± 0.207 NDVI**.

## 5. Discussion
### Vérification des hypothèses

**H1 : L'altitude est déterminante : plus on monte, moins l'effet de la tourbière est marqué.**

Cette hypothèse est vérifiée uniquement pour l'année sèche 2026. Le modèle de 2020 compte aucune interaction entre distance et altitude (coefficient `dist_km × alt_100m = 0` et `p = 0.852`). Pour 2026 le modèle quantifie interaction entre distance et altitude (coefficient `dist_km × alt_100m = 0.0011` et `p = < 0.001`). Cette intéraction est positive, c'est à dire que à mesure que l'altitude augmente, l'effect de la distance aux tourbières est moins marqué sur le NDVI.

**H2 : Pendant un été sec, près des tourbières le NDVI juin-août moyen des prairies et pâturages est plus élevé comparé a un été "normal"**

Cette hypothèse est vérifiée sur l'ensemble de nos points sauf à altitude maximal. En effet, selon notre modèle, en 2020 le NDVI perd -0.0046 par km de distance aux tourbières. En 2026 cette pente vaut (-0.0202 + 0.0011 x altitude) (intéraction `dist_km × alt_100m`). Or, nous savons que sur le canton de Neuchâtel les altitudes minimum et maxumum des prairies et pâturages se trouvent à: ~ 429m et ~1430m ([point 6.1 du code_maître](https://kikilepapillon.github.io/portfolio/content/mon-projet/#id-6-1-exploration-du-tableau-danalyse)). Donc, cette pente vaut au minimum -0.0045 (-0.0202 + 0.0011 x 14.30) et au maximum -0.0155 (-0.0202 + 0.0011 x 4.29). À altitude maximum cette pente est quasi égale et augmente à mesure que l'altitude décroit jusqu'à un maximal qui est 3.37x plus grand.

**ndvi_2020 = 0.6648 − 0.0046 x distance_km + 0.0098 x altitude_100m**

**ndvi_2026 = 0.3976 + (-0.0202 + 0.0011 x altitude_100m ) x distance_km + 0.0480 x altitude_100m − 0.0026 x altitude_100m²**

### Discussion des performance su modèle

Le R² de nos modèle est faible la distance et l'altitude expliquent ~ 10% du NDVI dans les deux années. Le RMSE, supérieur au MAE, indique quelques points très mal prédits sur les deux années. Les intervalles de prédiction sont larges, une largeur totale de 0.26 et 0.41 pour 2020 et 2026. Alors l'effet de la distance sur 10 km est d'environ 0.046 NDVI en 2020. les tendances sont réelles, mais le modèle ne permet pas de prédire précisément le NDVI d'un point donné. De plus, la carte des résidus (*figure 5.*) indique des zone entièrement rouges (résidus <0) ou entièrement bleues (résidus > 0), ce qui indique que Le modèle ne tient donc pas compte de facteurs qui varient à l'échelle locale, pour améliorer ce modèle il faudrait donc ajouter plus de variables tels que: type de sol, gestion agricole ou microclimat. 

## 6. Conclusion
Une réponse directe à la question en 3 à 4 phrases, avec les chiffres clés.


## Sources
1. MétéoSuisse (2020). *Bulletin climatologique été 2020*. https://www.meteosuisse.admin.ch/services-et-publications/publications/rapports-et-bulletins/2016/2020/bulletin-climatologique-ete-2020.html (consulté le 30.12.2026).
2. MétéoSuisse (2026). *Bulletin climatologique été 2026*, 10 septembre 2026. https://www.meteosuisse.admin.ch/services-et-publications/publications/rapports-et-bulletins/2026/bulletin-climatologique-ete-2026.html (consulté le 30.12.2026).
3. ESA, Sentinel-2 Collection 1 L2A : https://sentinels.copernicus.eu/-/collection-1-level-2a
4. ESA, Sentinel-2 MSI Technical Guide, Performance : https://sentinel.esa.int/web/sentinel/technical-guides/sentinel-2-msi/mission-performance (L2A, surface reflectance : https://sentinel.esa.int/documents/247904/685211/Sentinel-2-L2A-Data-Quality-Report-December-2020)
5. swisstopo, swissALTI3D, notes de publication 2013 : https://www.swisstopo.admin.ch/dam/fr/sd-web/PUpLNNR1gj9l/swissalti3d-release2013-FR.pdf
6. OFS, Statistique de la superficie : https://dam-api.bfs.admin.ch/hub/api/dam/assets/27205445/master
7. OFEV, Rapport explicatif sur la révision des annexes, 2025 : https://www.bafu.admin.ch/dam/fr/sd-web/vbEDLMxMq1h2/Rapport%2Bexplicatif%2Bsur%2Bla%2Br%C3%A9vision%2Bdes%2Bannexes%2Bdes%2Bordonnances%2Bdans%2Ble%2Bdomaine%2Bdes%2Bbiotopes%2Bd%E2%80%99importance%2Bnationale.pdf
8. swisstopo, swissBOUNDARIES3D, notes de publication 2011 : https://www.swisstopo.admin.ch/dam/fr/sd-web/8JnajYNPw9B0/swissboundaries3d-release2011-FR.pdf
9. Office fédéral de l'environnement (OFEV). (2018, 29 octobre). *Protection des marais* [9]. Berne : OFEV. https://www.parlament.ch/centers/documents/fr/bericht-bafu-urek-s-moorschutz-2018-10-29-f.pdf

</div>