# Géographie des commerces de seconde main à Lausanne

Zoé Derron — Projet individuel de géoinformatique

## 1\. Contexte et objectifs

L'essor de la seconde main pose la question de son inscription dans l'espace urbain. Ce projet étudie dans quelle mesure la répartition des commerces de seconde main à Lausanne est associée à la structure démographique des quartiers et à leur accessibilité. Trois hypothèses exploratoires sont formulées 

1. La présence de commerces augmente avec la densité résidentielle
2. La proportion de 20–39 ans et l'accessibilité aux transports publics
3. L'échelle des quartiers permet la jointure avec les données démographiques disponibles.



Les Zones foraines sont conservées dans les données mais exclues de la modélisation, car elles présentent un contexte territorial distinct.

## 2\. Méthodologie

Les secteurs statistiques proviennent de la [Ville de Lausanne](https://opendata.swiss/fr/dataset/secteurs-statistiques). Les commerces ont été recensés en combinant [OpenStreetMap/Geofabrik](https://download.geofabrik.de/europe/switzerland.html) et des sites web de commerces et d'associations (sources individuelles dans le GeoPackage). Les populations, densités et classes d'âge sont issues de l'[Aperçu démographique de Lausanne](https://www.lausanne.ch/officiel/statistique/themes/01-population.html), données 2025, publié en janvier 2026. Les arrêts proviennent de l'[OFT](https://data.geo.admin.ch/browser/#/collections/ch.bav.haltestellen-oev/items/haltestellen-oev), extrait téléchargé le 27 décembre 2026.

La chaîne automatisée sous Python supprime les doublons géométriques (168 à 84 secteurs), dissout les secteurs par quartier, joint les données démographiques par identifiant et compte spatialement les commerces. Les points d'exploitation OFT correspondant à des arrêts avec un mode de transport sont sélectionnés. Des zones tampons de 300 m autour des arrêts, y compris ceux situés hors des quartiers, sont fusionnées puis intersectées avec chaque quartier. L'accessibilité est la part de superficie couverte. Ce choix ne mesure ni les itinéraires à pied ni la fréquence des transports. Les calculs sont réalisés dans le système métrique LV95 (EPSG:2056).

Le modèle est une régression linéaire sur log(1 + nombre de commerces), avec trois variables standardisées sur les données d'entraînement : densité de population, proportion de 20–39 ans, couverture TP. Douze quartiers servent à l'entraînement et cinq au test, tirage stratifié par présence de commerces (graine 42, deux quartiers avec commerces, trois sans). La prédiction est retranscrite en nombre de commerces, limitée à zéro pour les valeurs négatives. Une référence naïve utilisant la moyenne d'entraînement est comparée au modèle. Les intervalles de prédiction à 95 % sur l'échelle logarithmique sont retranscrits sur l'échelle d'origine ; ils concernent une observation individuelle et reposent sur les hypothèses du modèle linéaire.

## 3\. Résultats et incertitudes

Les 27 commerces recensés se concentrent dans le Centre (il y en a 13, soit 48 %), puis Sous-Gare/Ouchy (4) et Maupas/Valency (3). Neuf des 17 quartiers urbains ne contiennent aucun commerce dans cet inventaire. La couverture de proximité est élevée dans la majorité des quartiers ; elle varie de 61,4 % à 100 %.

Les corrélations exploratoires entre le nombre de commerces et les variables explicatives sont positives : 0,57 avec les 20–39 ans, 0,31 avec la densité, 0,25 avec la couverture TP. Ces associations ne démontrent pas de causalité. L'accessibilité varie peu entre plusieurs quartiers centraux et ne suffit pas à expliquer les concentrations commerciales.

|Modèle, échantillon de test|MAE (commerces)|RMSE (commerces)|R²|
|-|-:|-:|-:|
|Régression|2,49|5,20|−0,034|
|Moyenne d'entraînement|3,05|5,40|−0,113|

Le modèle améliore légèrement la référence mais conserve un R² négatif : il n'a donc pas de pouvoir prédictif convaincant. Il sous-estime surtout le Centre (résidu de +11,62 commerces), quartier tenu à l'écart lors de l'entraînement. Ce résultat suggère que des facteurs absents du modèle, dont la centralité commerciale, les loyers ou les flux de visiteurs, pourraient être importants. L'échantillon est très petit et les observations spatialement proches ne sont pas nécessairement indépendantes.

La densité officielle, arrondie au dixième, implique une incertitude d'arrondi de ±0,05 hab/ha ; celle du pourcentage d'étrangers est de ±0,05 point de pourcentage. Ce ne sont pas des estimations de l'erreur totale. L'incertitude de position des boutiques et des arrêts n'est pas documentée ; les coordonnées d'adresse ne garantissent pas celle de l'entrée et l'inventaire peut être incomplet. La sensibilité cartographique est quantifiée en comparant des rayons de 250 et 350 m : l'écart médian de couverture est de 5,44 points de pourcentage dans les quartiers urbains. La largeur médiane des intervalles individuels à 95 % est de 5,82 commerces. Ces intervalles sont conditionnels aux hypothèses du modèle et n'intègrent pas toutes les erreurs de mesure.

## 4\. Données et reproductibilité

Le projet empaqueté contient le GeoPackage, le notebook maître, le projet QGIS, les métadonnées, les figures, le README et le fichier d'environnement. Les sources détaillées et les licences sont documentées dans le dossier documentation.

Téléchargement du ZIP : 
[Télécharger mon projet complet (.zip)](https://unils-my.sharepoint.com/:u:/r/personal/zoe_derron_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fzoe%5Fderron%5Funil%5Fch%2FDocuments%2FG%C3%A9oinfo2%2Fprojet%20perso%2FDERRONZOE%5Ffriperies%5FLausanne%2FDerron%5FZoe%5Fprojet%2Ezip&parent=%2Fpersonal%2Fzoe%5Fderron%5Funil%5Fch%2FDocuments%2FG%C3%A9oinfo2%2Fprojet%20perso%2FDERRONZOE%5Ffriperies%5FLausanne&share=cQqG79frqdsWRaaIDtmtslOEEgUDPHdvRBCJAT1zKg5Do0HlIQ)

## Figures et annexe méthodologique

![Commerces recensés](img/01_commerces.png)

*Figure 1 – Répartition des friperies à Lausanne.*

![Accessibilité](img/02_accessibilite.png)

*Figure 2 – Accessibilité aux transports publics.*

![Analyse exploratoire](img/03_exploration.png)

*Figure 3 – Relations entre les variables explicatives et le nombre de friperies. Sources : Ville de Lausanne, OFT, OpenStreetMap et inventaire des commerces. Réalisation : Zoé Derron, décembre 2026.*

![Résidus](img/04_residus.png)

*Figure 4 – Répartition spatiale des résidus.*

![Prédictions](img/05_predictions.png)

*Figure 5 – Nombre de friperies prédit par quartier.*

![Incertitudes](img/06_incertitudes.png)

*Figure 6 – Incertitudes associées aux prédictions.*

### Schéma de la chaîne de prétraitement

![Chaîne de géotraitements](img/schema_geotraitements.png)

*Figure 7 – Chaîne de géotraitements du projet individuel.*

### Utilisation de l'ia
L'utilisation de l'IA dans ce travail a été utilisé comme outil d'assistance, notamment pour compléter les géodonnés, pour une aide dans les codes python et pour une aide lors de la structuration du travail.

