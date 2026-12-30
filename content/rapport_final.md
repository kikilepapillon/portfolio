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
- **H1** : Pendant un été sec, près des tourbières le NDVI juin-août moyen des prairies et pâturages est plus élevé.
- **H2** : L'altitude est déterminante : plus on monte, moins l'effet de la tourbière est marqué.
- **H3** : Pendant un été sec certains marais de basse altitude s'assèchent et ne soutiennent plus la végétation voisine. 

## 3. Méthodologie
### 3. 1 Origine des données
| Nom | Fournisseur | Type | URL | Date de téléchargement | Système de coordonnées | Résolution | Rôle | Incertitude |
|---|---|---|---|---|---|---|---|---|
| Sentinel-2 L2A, juin-août 2020 et 2026 | Copernicus | Raster | https://dataspace.copernicus.eu | [07.12.2026 et 29.12.2026] | UTM 31N/32N (EPSG:32631/32632) | 10 m (SCL 20 m) | Variable à expliquer (NDVI) | Localisation : environ ±12,5 m [3], Réflectance : environ ±5 % [4]|
| Inventaire des hauts-marais  | OFEV | Vecteur (polygones) | https://data.geo.admin.ch/browser/index.html#/collections/ch.bafu.bundesinventare-hochmoore | [07.12.2026] | EPSG:2056 | échelle 1:25 000 [7]| Variable explicative | pas communiqué |
| swissALTI3D | swisstopo | Raster | https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d | [07.12.2026] | EPSG:2056 | 10 m | Variable explicative (altitude) | ±0,5 m [5] |
| Statistique de la superficie (Arealstatistik) | OFS | Vecteur (points, maille de 100 m) | https://statistik.admin.ch/fr/asset/36824941 | [07.12.2026] | EPSG:2056 | 100 m | Masque prairies et pâturages | Position exacte (grille fixe de 100 m) [6] |
| swissBOUNDARIES3D (limite cantonale) | swisstopo | Vecteur (polygones) | https://www.swisstopo.admin.ch/de/landschaftsmodell-swissboundaries3d | [07.12.2026] | EPSG:2056 | sans objet | Zone d'étude, habillage des cartes |  Précision élevée (basée sur la mensuration officielle) [8] |

**Explaction choix haut marais:** Un haut-marais est synonyme de tourbière. Les hauts-marais sont des tourbières car leur sous-sol est constitué d'une épaisse couche de tourbe, alimentée essentiellement par les précipitations [9].
### 3.2 Chaîne de pré-traitement

**Données vectorielles** (Voir le [point 5.2 du code_maître](https://kikilepapillon.github.io/portfolio/content/mon-projet/#id-5-2-donn-es-vectorielles) pour l'explication détaillée.)

1. **Création de la zone d'étude**: seléction  sur swissBOUNDARIES3D 
**Données rasters**
1. **NDVI** : (B08 − B04) / (B08 + B04), moyenné sur juillet-août, avec masque des nuages (bande SCL).
2. **Échantillonnage** : un point par pixel de prairie ou de pâturage du canton.
3. **Variables explicatives** : distance au haut-marais le plus proche (km), altitude (100 m), pente (°), exposition (cos et sin).
4. **Modèle** : régression linéaire (OLS) du NDVI, une par année ; 2026 avec un terme d'altitude au carré. Erreurs robustes (HC3).
5. **Évaluation** : 80 % des points pour l'apprentissage, 20 % pour le test (graine fixée), R², RMSE et MAE sur le test.
6. **Incertitude** : intervalle de prédiction à 95 % par prédiction conforme, vérifié sur le test.
## 4. Résultats 
### 4.1 Performance des modèles
| Année | R² | RMSE | MAE |
|---|---|---|---|
| 2020 | [ ] | [ ] | [ ] |
| 2026 | [ ] | [ ] | [ ] |

### 4.2 Effet de la distance et de l'altitude
- 2020 : [ ] NDVI par km ; 2026 : [ ] NDVI par km. [signe, significativité, comparaison]
- Altitude : [ ] NDVI par 100 m.
- *Figure : NDVI en fonction de la distance et de l'altitude (2020 et 2026).*

### 4.3 Prédictions et incertitude
- *Figure : cartes des NDVI prédits (2020 et 2026).*
- Intervalle de prédiction à 95 % : ± [ ] en 2020, ± [ ] en 2026. Couverture sur le test : [ ] % et [ ] %.

## 5. Discussion
- **H1** : [vérifiée / en partie / non], parce que [chiffres].
- **H2** : [ ]
- **H3** : [ ]
- **Limites.** R² faible (la distance et l'altitude expliquent peu), autocorrélation spatiale des résidus, le NDVI est un indicateur indirect, choix d'une seule année par type d'été, effet de la distance mêlé à l'altitude.
- **Pistes.** [ex. prendre plusieurs étés, ajouter le type de sol, tester l'autocorrélation spatiale (Moran)]

## 6. Conclusion
Une réponse directe à la question en 3 à 4 phrases, avec les chiffres clés.
## 7. R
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